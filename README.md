# Ancho de banda vs. voz y telemetría bajo carga en una LTE privada emulada (srsRAN + Open5GS, ZMQ)

Proyecto de Redes Móviles 1 — Victor Felix Quispe Chavez, FIEE-UNI.

**Pregunta.** ¿Cuánta SNR necesita una celda de 1,4 MHz frente a una de 5 MHz y una de 10 MHz para sostener a la vez
voz y telemetría, con y sin carga, y qué margen de pérdida equivale a eso si ambas transmiten la misma potencia total?

**Por qué emulado.** No hubo USRP B210 disponible. La HackRF One es half-duplex y no puede operar un eNB LTE FDD.
Por eso la radio se reemplaza por ZMQ (muestras I/Q por TCP) y el canal por el emulador AWGN de srsENB.

![Arquitectura](docs/arquitectura.png)

## Diseño

| Factor | Valores |
|---|---|
| Ancho | 6, 25 y 50 PRB (1,4, 5 y 10 MHz), banda 3, EARFCN 1575; se corren en ese orden |
| Canal | AWGN de bajada en srsENB (`[channel.dl.awgn] snr`): 20, 10, 5, 0 dB (fase 1) y −4, −2, 2, 3 dB (fase 2); subida sin degradar |
| Carga | 0 y D2 = 4,2 Mbps = 1,5 × 2,79 Mbps medidos con 6 PRB (UDP de bajada, misma tasa en los tres anchos) |
| Servicios | Voz emulada G.711 (50 pps, 172 B, bajada y subida) + telemetría (85 B cada 1 s, subida) |
| Repeticiones × duración | 2 × 90 s en la matriz base (fases 1 y 3); 1 × 90 s en los niveles bajos (fase 2) |

**Éxito conjunto** (fijado antes de medir): attach; MOS ≥ 3,6 en bajada y en subida; telemetría con PDR ≥ 0,99 y D95 ≤ 1 s.

**Eje X = SNR medida** por el UE (`dl_snr` de `ue_metrics.csv`), no la configurada.
El emulador suma el ruido sobre toda la tasa de muestreo, así que no reproduce la concentración de potencia del canal angosto.
Esa ganancia se suma después de forma analítica: 10·log10(N/6), es decir 6,2 dB frente a 5 MHz y 9,2 dB frente a 10 MHz.
Margen equivalente de 1,4 MHz frente a un ancho de N PRB = [SNR_umbral(N) − SNR_umbral(6)] + 10·log10(N/6).

![Flujo de cada corrida](docs/flujo_corrida.png)

## Requisitos

- VM con `docker_open5gs` funcionando por ZMQ (`4g-volte-deploy.yaml`, `srsenb_zmq.yaml`, `srsue_zmq.yaml`).
- Los contenedores `srsenb_zmq` y `srsue_zmq` creados al menos una vez con `docker compose -f ... up -d`.
- Python 3 con `pandas`, `numpy` y `matplotlib` en la VM: `sudo apt install -y python3-pandas python3-matplotlib`.

## Reproducir el experimento

Orden exacto de ejecución. Cada fase tiene su archivo en `fases/`; `correr_matriz.sh` guarda una copia de la configuración usada en `resultados/`.

```bash
# 0. Red: núcleo y contenedores ZMQ (docker_open5gs)
cd ~/docker_open5gs && set -a; source .env; set +a
sudo sysctl -w net.ipv4.ip_forward=1
docker compose -f 4g-volte-deploy.yaml up -d
docker compose -f srsenb_zmq.yaml up -d; sleep 6; docker compose -f srsue_zmq.yaml up -d

cd ~/lte-zmq-anchobanda
# 1. Piloto: validación y capacidad (fija CARGA_D2_MBPS = 1,5 × carga_rx_mbps)
sudo ./scripts/piloto.sh base
sudo ./scripts/piloto.sh capacidad

# 2. Fase 1: matriz base (24 corridas, ~50 min)
cp fases/fase1_matriz_base.env config.env && sudo ./scripts/correr_matriz.sh
# 3. Fase 2: niveles bajos sin carga (12 corridas, ~25 min)
cp fases/fase2_niveles_bajos.env config.env && sudo ./scripts/correr_matriz.sh
# 4. Fase 3: segunda repetición de la matriz base (24 corridas, ~50 min)
cp fases/fase3_repeticion2.env config.env && sudo ./scripts/correr_matriz.sh

# 5. Análisis de todas las corridas
python3 scripts/analizar.py resultados
```

## Uso general

```bash
cd ~/lte-zmq-anchobanda
nano config.env                       # revisar rutas y nombres de contenedores
sudo ./scripts/piloto.sh base         # cada ancho sin ruido: ¿attach, voz y telemetría OK?
sudo ./scripts/piloto.sh capacidad    # capacidad de 6 PRB -> CARGA_D2_MBPS = 1,5 x carga_rx_mbps
sudo ./scripts/piloto.sh snr "30 15 10 5 2 0"   # dónde empieza a fallar -> elegir SNR_LIST
nano config.env                       # fijar CARGA_D2_MBPS y SNR_LIST
sudo ./scripts/correr_matriz.sh       # automático; se puede cortar y relanzar
python3 scripts/analizar.py resultados
```

`analizar.py` genera `kpi_por_corrida.csv`, `resumen.csv`, `umbrales.csv`, `margen_equivalente.csv` y
tres figuras: `fig1_exito_vs_snr.png`, `fig2_servicios.png` y `fig3_umbral.png`.

## Archivos

| Archivo | Función |
|---|---|
| `config.env` | Parámetros del experimento |
| `scripts/set_config.py` | Edita `enb_zmq.conf`, `rr_enb_zmq.conf` y `ue_zmq.conf` (guarda `*.orig` la primera vez) |
| `scripts/trafico.py` | Emisor/receptor de voz, telemetría y carga; registra cada paquete con su marca de tiempo |
| `scripts/correr_corrida.sh` | Una corrida completa (configurar, reiniciar, attach, tráfico, recolectar) |
| `scripts/correr_matriz.sh` | Matriz completa en orden aleatorio dentro de cada ancho |
| `scripts/piloto.sh` | Pruebas cortas previas |
| `scripts/analizar.py` | KPI, éxito conjunto, causa del fallo, umbrales y figuras |

Cada carpeta de `resultados/` guarda la configuración exacta usada (`enb_zmq.conf`, `ue_zmq.conf`), los CSV de paquetes,
las métricas del UE y del eNB y la consola de ambos.

## Limitaciones

- Canal emulado (AWGN), no medición por aire; sin desvanecimiento ni interferencia.
- Solo se degrada la bajada; la subida se afecta solo a través del control de bajada (concesiones, ACK/NACK).
- Un solo UE: voz, telemetría y carga comparten el bearer por defecto (QCI 9); no se evalúa la prioridad QCI 1 de VoLTE.
- Voz emulada con MOS objetivo (E-model, aproximación de Cole y Rosenbluth; G.711, Bpl = 25,1, búfer de 60 ms).
- El margen equivalente supone que la SNR por subportadora escala con 1/N_PRB a potencia total fija.
