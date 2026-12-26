# Segmentación y valor de clientes en retail online

> Estado: en construcción

## Problema de negocio
- ¿Qué clientes generan la mayor parte del ingreso?
- ¿Cómo retiene cada cohorte?
- ¿Cuánto comprará cada segmento en los próximos meses?

## Datos
- Fuente: [Online Retail II, UCI](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- Periodo: 01/12/2009 a 09/12/2011, minorista online del Reino Unido
- Licencia: CC BY 4.0
- Cita: Chen, D. (2012). Online Retail II. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

Los datos crudos no se incluyen en este repositorio.

## Plan
- [ ] Exploración y calidad de datos
- [ ] Modelo dimensional
- [ ] Carga a MySQL
- [ ] RFM, cohortes, K-means y reglas de asociación
- [ ] Incertidumbre: bootstrap, intervalos y Montecarlo
- [ ] Tablero en Power BI
- [ ] Conclusiones

## Herramientas
Python, SQL, MySQL, Power BI

## Limitaciones
Datos de un solo minorista, de hace más de diez años. Hay valores faltantes y las facturas que empiezan por "C" son cancelaciones.
