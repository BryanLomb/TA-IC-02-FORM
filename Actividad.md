## Propósito

Cada estudiante investiga cómo dos familias de bases de datos distribuidas resuelven el compromiso entre consistencia, disponibilidad y escalabilidad. Las bases NewSQL (por ejemplo, CockroachDB, YugabyteDB o Google Spanner) mantienen transacciones ACID y SQL en varios nodos; las NoSQL (por ejemplo, Cassandra o MongoDB) suelen relajar la consistencia para ganar disponibilidad y escalabilidad. Lo que aprenda lo aplicará en su informe TA-IND-03.

## Instrucciones

1. **Selección.** Elija un sistema NewSQL y uno NoSQL de los vistos en clase o justificados por usted.
2. **Ficha comparativa.** Compare ambos en una tabla con estos criterios: modelo de datos; forma de fragmentar (por rango o por hash); replicación (número de réplicas por defecto, protocolo de consenso como Raft o Paxos, o replicación sin líder); niveles de consistencia que ofrece; comportamiento ante una partición de red según CAP y PACELC; soporte de transacciones; caso de uso típico.
3. **Análisis.** En una o dos páginas, explique con sus propias palabras cuál de los dos usaría para el PFC de su equipo y por qué, apoyándose en las consultas y escrituras frecuentes del PFC.
4. **Fuentes.** Al menos 4 referencias en formato IEEE con biblatex, de las cuales al menos 2 son artículos indexados con DOI verificable y el resto documentación oficial de los sistemas. Cada referencia debe existir y sus datos deben corresponder exactamente a la obra real.
5. **Documento en LaTeX (2 a 3 páginas)** en un repositorio GitHub público individual, con su PDF compilado y el README.md con las instrucciones de compilación. Incluya la declaración de uso de inteligencia artificial.
6. **SGA.** En la tarea del SGA se sube solamente un documento PDF de UNA SOLA página con sus datos identificativos y la URL del repositorio, escrita completa en una sola línea.

## Lista de verificación (sin calificación)

|Aspecto|Se cumple si|
|---|---|
|Ficha|Los siete criterios están completos para ambos sistemas y cada dato tiene fuente|
|Análisis|La elección para el PFC se justifica con sus consultas y escrituras frecuentes|
|Fuentes|Son verificables, están en formato IEEE y al menos 2 son artículos con DOI|
|Documento|Compila desde el repositorio e incluye la declaración de IA|