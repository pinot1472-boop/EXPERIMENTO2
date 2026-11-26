# Bot de tendencia (ruptura Donchian + trailing ATR) para BingX + Telegram + Railway

Sustituye al bot Quasimodo, que en backtest (1.544 operaciones, 365 días) dio R neto negativo y ninguna variante pasó la validación.

## Estrategia
- **Entrada** al cierre de vela: LARGO si cierra por encima del máximo de las últimas `BREAK_LEN` (20) velas y sobre la EMA`EMA_LEN` (100); CORTO al revés.
- **Stop inicial**: `K_STOP` (3) × ATR.
- **Salida**: solo por stop. Al cierre de cada vela el stop avanza hasta *extremo desde la entrada ∓ `K_TRAIL` (3) × ATR*, solo a favor. Sin objetivo fijo: se pierde a menudo (win 30-45 %) y las ganadoras largas pagan.
- Una operación por moneda. `MAX_OPEN` posiciones a la vez; si hay más señales, entran primero las rupturas más fuertes.
- Temporalidad por defecto **4h** (los costes pesan menos que en temporalidades bajas).

**Esto es una hipótesis, no una promesa.** Seguir tendencia es la familia de estrategias con más respaldo en cripto, pero nadie garantiza que funcione en tu universo y periodo. El backtest decide.

## Archivos (todos en la raíz)
| Archivo | Función |
|---|---|
| main.py | Escáner por temporalidad, señales, estado periódico, alerta si la API falla |
| strategy.py | Señal + regla de gestión (`advance`), la misma en backtest, papel y real |
| trader.py | Papel o real: apertura, trailing (mueve el stop en BingX), cierre y estadísticas |
| backtest.py · analiza_csv.py | Validación con datos reales de BingX (sin claves). `analiza_csv.py` separa TRAIN/TEST, usa error agrupado por semana, estresa costes, simula la cuenta con `MAX_OPEN` y da un veredicto con criterios fijos; también analiza las operaciones cerradas en papel (`--state state.json`) |
| screener.py | Busca entre ~40 señales/indicadores x 3 salidas x temporalidades, con train/test, purga y calibración del azar (p-valor empírico, sustitutas en paralelo) |
| selftest.py | Comprueba el propio buscador con datos sintéticos: con ruido no debe encontrar nada, con momentum fuerte sí |
| bingx.py · telegram_bot.py · indicators.py · config.py | Soporte |

## Paso 1 · Validar antes de nada
```
pip install -r requirements.txt
python backtest.py --tfs 4h,1d --symbols 100 --days 730 --out trades.csv
python analiza_csv.py --file trades.csv
```
Criterio para seguir (fíjalo antes de ver el resultado), medido **en el TEST** (fuera de muestra): **R neto > 0, t agrupado por semana ≥ 2, IC95 % que no incluya 0, positivo con costes ×2, positivo sin las 5 mejores monedas, ≥ 300 operaciones**, LONG y SHORT ambos positivos y cuenta simulada con `MAX_OPEN` > 0. `analiza_csv.py` lo comprueba y solo dice PASA si se cumplen todos. Si el CSV no trae fecha de corte (backtest.py): `--split AAAA-MM-DD` o `--split-frac 0.6`.
`--breaks 20,55` o `--ktrails 2,3,4` comparan variantes, pero cada variante extra sube la probabilidad de un falso positivo: elige UNA configuración con la mitad antigua de los datos y confírmala en la reciente.
El backtest no limita posiciones simultáneas (`MAX_OPEN`) y las señales de tendencia suelen llegar todas a la vez: el bot real operará menos que el backtest y con más correlación.

## Paso 2 · Papel (`DRY_RUN=true`, por defecto)
El bot abre operaciones virtuales, mueve el trailing y te manda cada cierre y el acumulado (n, win, R neto medio, PF) por Telegram. Deja correr semanas: son datos fuera de muestra, los únicos que valen de verdad.

## Paso 3 · Real (solo si 1 y 2 salen bien)
`DRY_RUN=false`. Riesgo = `RISK_PCT`% del equity entre entrada y stop, limitado por margen × apalancamiento. Entrada a mercado + STOP_MARKET; cada cierre de vela el stop se mueve en BingX (se coloca el nuevo antes de cancelar el viejo). Si no se puede colocar el stop inicial, la posición se cierra al instante. Empieza en demo (`BINGX_BASE_URL=https://open-api-vst.bingx.com`) y con riesgo pequeño.

## Despliegue (Railway)
1. Sube todos los archivos a un repo de GitHub. 2. Railway → Deploy from GitHub repo.
3. Variables: las de `.env.example` (mínimo `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`; las claves de BingX solo para modo real). **Las variables de Railway pisan los valores por defecto**: borra las del bot anterior (`TIMEFRAMES`, `MAX_COST_R`, `RISK_PCT`, `LEVERAGE`, `MAX_OPEN`…) o actualízalas.
4. Volume en `/data` y `STATE_FILE=/data/state.json` para no perder las operaciones abiertas ni las estadísticas al reiniciar.
5. API de BingX: permisos de lectura y trading de futuros (sin retiros), restringida por IP si puedes.

## Límites a tener presentes
- Las pérdidas de tendencia llegan en rachas (mercado lateral): habrá semanas seguidas en negativo incluso si la estrategia es buena.
- Con apalancamiento puedes ser liquidado; el stop se ejecuta a mercado y en huecos puede salir peor que el precio fijado.
- No es consejo financiero.

## Buscador masivo (screener.py)
Prueba ~40 señales (Donchian, cruces de EMA, RSI, Bollinger, MACD, Supertrend, ROC, estocástico, volumen, velas, rachas...) con 3 formas de salir,
todas con las mismas reglas y costes, y las mide en dos tramos: **train** (primer 60 %, donde se elige) y **test** (último 40 %, donde se confirma).
Una operación de train que termina después del corte se descarta (purga) para que no se cuele información del test.
```
python screener.py --tfs 1h,4h --symbols 60 --days 730 --null 20 --jobs 4
python analiza_csv.py --file screener_top_trades.csv
python selftest.py          # opcional: comprueba que el método no se inventa ventajas (y que detecta una real fuerte)
```
Probar muchas combinaciones garantiza que algunas parezcan rentables por azar. Por eso repite todo el proceso con `--null` series sustitutas sin
dirección predecible (cada barra reflejada al azar) y compara. La prueba decisiva es **"la elegida por train → su t en test"** frente a lo que da
ese mismo proceso con series sin ventaja: el **p-valor empírico** debe ser ≤ 0.05 (con 20 sustitutas el mínimo posible es 0.048). Aun así, una
superviviente es una candidata: hay que confirmarla en papel con datos nuevos.

## Cómo leer los resultados (y qué no se puede concluir)
- **Mira el test, no el total.** Medir una configuración elegida por train sobre todo el periodo mezcla los datos con los que se eligió.
- **El t simple miente.** Con operaciones solapadas y señales que llegan todas a la vez, un t de 5 puede ser 0.4 al agrupar por semana.
- **Potencia limitada.** Con ~3.000 operaciones en test el error es ~0.05 R: solo se distingue de cero una ventaja ≥ 0.10 R por operación. Una ventaja real de 0.05 R sería invisible.
- **Sesgos que favorecen al backtest:** el universo son las monedas activas hoy (las deslistadas no aparecen), el deslizamiento de 0.03 % es optimista en monedas pequeñas (prueba ×2 y ×3), y no se modela el funding de los perpetuos en operaciones que duran días.
- **Con `MAX_OPEN` el bot toma solo ~15 % de las señales** cuando llegan en bloque; el retorno depende de cuáles escoge, y eso es suerte.

## Papel y análisis honesto
```
python analiza_csv.py --state state.json --tf 4h      # operaciones cerradas en papel: todo cuenta como fuera de muestra
```
