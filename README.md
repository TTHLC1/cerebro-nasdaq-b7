# Cerebro Nasdaq B7 · bot gratuito para MetaTrader 4 y 5

Bot del canal de YouTube **Cerebro Estadístico**. Opera el **Nasdaq 100** con velas de **1 hora**, take profit del **0,9 %** y stop loss del **0,3 %** del precio. Antes de cada entrada, un **cerebro estadístico** estima la probabilidad de que la operación acabe en stop loss y decide si entra o no. En el panel del gráfico te explica por qué.

## ⬇️ Descarga

### [Descargar Cerebro-NASDAQ-B7.zip](https://github.com/TTHLC1/cerebro-nasdaq-b7/releases/latest/download/Cerebro-NASDAQ-B7.zip)

Gratis y sin registro. Dentro del zip:

| Carpeta / archivo | Qué es |
|---|---|
| `MT4/MQL4/...` | El bot para MetaTrader 4 (`.ex4`) y los archivos del cerebro |
| `MT5/MQL5/...` | El bot para MetaTrader 5 (`.ex5`) y los archivos del cerebro |
| `Guia ... MT4.pdf` / `Guia ... MT5.pdf` | Instalación, configuración y cómo leer el panel |

## Instalación rápida (MT4; en MT5 es igual con la carpeta MQL5)

1. En MetaTrader: **Archivo > Abrir carpeta de datos**.
2. Copia ahí la carpeta **MQL4** del zip (acepta combinar carpetas).
3. Reinicia MetaTrader. El bot sale en el **Navegador > Asesores expertos**.
4. Arrástralo al gráfico del **Nasdaq** de tu bróker (NAS100, USTECH, US100, USTEC…), marca **Permitir trading en vivo** (en MT5, **Permitir Algo Trading**) y activa el botón de trading automático.
5. Al arrancar descarga por su cuenta las velas que le faltan (tarda unos minutos). Si el panel sigue avisando, abre los gráficos que te dice y pulsa la tecla **Inicio** (Home) varias veces.

Todo lo demás (configuración, modo demo, cómo leer el panel) está en la guía PDF.

## Configuración

Solo tiene 5 ajustes: **riesgo por operación (%)**, **lote fijo**, **modo demo** (funciona igual pero sin abrir órdenes), **mostrar panel** y **número mágico**. El nombre del Nasdaq en tu bróker, el sufijo de los pares y la hora del servidor se detectan solos.

## El backtest

Desde diciembre de 2016, cuando el cerebro empieza a decidir, con un 1 % de riesgo por operación y costes incluidos:

| | Operaciones | Resultado | Peor caída |
|---|---|---|---|
| Sin cerebro (todas las señales) | 6.987 | −121,8 % | −206,1 % |
| **Con cerebro (las que acepta)** | **1.781** | **+133,1 %** | **−47,4 %** |
| Las que no acepta | 5.206 | −254,9 % | −329,2 % |

Con cerebro también hubo años en negativo. El stop no siempre se ejecuta al precio exacto: si el mercado salta, la pérdida puede ser mayor del 1 %. Ya está descontado en los resultados.

Todas las operaciones, una a una, están en el video del backtest del canal.

## ⚠️ Aviso de riesgo

Material **educativo**. No es asesoramiento financiero ni una promesa de resultados. Operar con índices y apalancamiento puede hacerte perder todo el dinero de la cuenta. Un backtest es el pasado: **pruébalo primero en una cuenta demo** y nunca arriesgues dinero que no puedas permitirte perder.
