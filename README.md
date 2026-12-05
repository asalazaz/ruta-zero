# 🦈 Ruta Zero · Data Tank Medellín


**Encargo:** Metro
**Equipo:** @asalazaz Anderson salazar (Capitán del repo) · @mikemg89 Mayckoll Gudiño
 (Domador de la IA) · Luis Gabriel Céspedes @lgcelo)
Maria Alejandra Tavera @malejataverabusiness (Analista) · Jessica Mora (jamora1896)
Heidy Tirado @hadytg23-glitch (Anfitrión)


**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
¿Qué modo de transporte perdió más pasajeros en 2020, en porcentaje?

## 💡 El hallazgo
Entre enero y noviembre de 2020, el metro fue el modo de transporte que registró la mayor pérdida de pasajeros, con una disminución del 50,7 %. Diciembre se excluyó del análisis porque el conjunto de datos solo contiene registros de ese mes para la línea A del metro, por lo que la información está incompleta y no permite una comparación equivalente.


<img width="545" height="359" alt="image" src="https://github.com/user-attachments/assets/83471f86-50be-44cc-b864-5b217fa415ae" />


<img width="542" height="359" alt="Grafico 1" src="https://github.com/user-attachments/assets/757cc291-bc37-4097-9968-575a2a19430e" />


## 🤖 El modelo
- **Ruta:** 🌿 Brote (Python)
- **Qué predice:**
  
Pasajeros esperados en 2020: 183,768,552
Pasajeros reales en 2020:    87,497,406
Pasajeros perdidos:          96,271,148

- **Con qué pistas:** Tendencia y la temporada
- **Qué tan bien funciona:** En 2019 el modelo se equivocó en promedio 13.1 % cada mes
- **Archivos:** https://github.com/asalazaz/ruta-zero/blob/main/rutas/brote_metro.ipynb

## ✅ IA y verificación
- **Lo que hizo Claude:**

1. Leí y revisé los datos

Abrí el CSV y vi que tiene 1.282 filas, donde cada fila es un mes de una línea. También encontré tres cosas que afectan el análisis:

La columna tipo (Metro, Metrocable, etc.) no la usaba el cuaderno.
Falta diciembre de 2020 en todas las líneas menos en la Línea A.
Algunas líneas nacieron después de 2011, y sus ceros iniciales no son caídas de pasajeros sino meses en que aún no operaban.
2. Ejecuté el cuaderno

Corrí la lógica del cuaderno con sus datos. Entrené un modelo de regresión con 2011-2019, que aprende la tendencia y la temporada, y lo usé para predecir 2020 como si no hubiera pandemia. La diferencia con lo real son los pasajeros perdidos. El resultado fue 96 millones para la Línea A, con un error del modelo de 13,1 % en 2019.

3. Comparé los dos archivos

El segundo CSV resultó idéntico al primero, fila por fila. Se lo dije para que no pensaran que habían corregido algo.

4. Respondí la pregunta 1 con otro método

Para comparar modos no usé el modelo, porque varias líneas no tienen suficiente historia. Comparé enero a noviembre de 2020 contra el mismo periodo de 2019. Dejé fuera diciembre para que ninguna línea quedara con un mes de menos.

Este método supone que 2020 habría sido igual a 2019, sin crecimiento. Por eso da una pérdida un poco menor que la del modelo, y es una limitación que conviene mencionar en el README.

5. Armé la hoja de cálculo

Puse el CSV en una hoja y construí las tablas con fórmulas que lo leen, en vez de pegar números calculados aparte. Así cualquiera del equipo puede auditar cada cifra, y las celdas amarillas permiten cambiar los años. Después recalculé el libro, no hubo errores en las 80 fórmulas, y comprobé que los totales coincidieran con mi análisis anterior.

Lo que no hice
No inventé ningún dato: las cifras salen todas del CSV.
No expliqué por qué la Línea L (Arví) cayó 70 %. Dije que podía ser por su carácter turístico, pero eso es una hipótesis que deben verificar ustedes.
No saqué conclusiones fuertes sobre qué modo "perdió más", porque la diferencia entre modos es menor de 5 puntos.

- **Lo que verificamos nosotros:**
Pasajeros perdidos en 2020 por modo de transporte · Metro de Medellín					
Año base	2019	Año pandemia	2020	Hasta el mes	11
					
Modo	Pasajeros año base	Pasajeros año pandemia	Pasajeros perdidos	Caída %	
Metro	175.167.326	86.365.512	88.801.814	50,7%	
Tranvía	9.188.087	4.602.681	4.585.406	49,9%	
Metroplús	26.622.618	13.541.222	13.081.396	49,1%	
Metrocable	13.407.216	6.991.076	6.416.140	47,9%	
Buses integrados	33.887.871	18.214.626	15.673.245	46,3%	
Todo el sistema	258.273.118	129.715.117	128.558.001	49,8%	
					
Notas					
Fuente: metro_pasajeros_mensual.csv (hoja Datos), subido por el equipo. Los valores se calculan con SUMIFS sobre esa hoja.					
Se compara enero a noviembre de 2020 contra el mismo periodo de 2019, porque diciembre de 2020 solo existe para la Línea A.					
Supuesto: 2020 habría sido igual a 2019 (sin crecimiento). El modelo del cuaderno proyecta crecimiento y da cifras algo mayores.					
Las celdas amarillas (año base, año pandemia, mes límite) se pueden cambiar y todo se recalcula.					
Las diferencias entre modos son pequeñas (menos de 5 puntos); no las traten como concluyentes.					
<img width="998" height="698" alt="image" src="https://github.com/user-attachments/assets/dcc59d8a-c7e1-4b2d-b697-b66a8dcf8c55" />

  

## 📣 Nuestra recomendación
Recomendamos que la ciudad haga un seguimiento mensual de la recuperación de pasajeros por modo y línea, comparando cada mes con el mismo mes de 2019. Dado que el metro registró la mayor caída porcentual (50,7 % entre enero y noviembre de 2020) y es el modo que más pasajeros moviliza, debería ser una prioridad en los planes de recuperación de la demanda, sin descuidar los demás modos, que también cayeron más de 46 %.


## 🧠 Lo que aprendimos

Aprendimos que, para comparar años de forma justa, hay que usar los mismos meses y revisar si faltan datos antes de sacar conclusiones. También que la IA ayuda a analizar más rápido, pero el equipo debe verificar las cifras y distinguir entre lo observado en los datos y lo estimado por un modelo.

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
