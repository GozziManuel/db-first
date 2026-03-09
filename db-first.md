| Nome Colonna   | Tipo di Dato            | Attributi           | Indice      |
| -------------- | ----------------------- | ------------------- | ----------- |
| Id             | BIGINT                  | UNIQUE, AI, NOTNULL | PRIMARY KEY |
| Modello        | VARCHAR(30)             | NOTNULL             |             |
| Chilometraggio | MEDIUMINT, DOUBLE(10,2) | NOTNULL             |             |
| Prezzo         | BIGINT DECIMAL(12, 2)   | NOTNULL             |             |
| Carburante     | VARCHAR (20)            | NOTNULL             |             |
| Incidenti      | TEXT                    | NULL                |             |
| Targa          | CHAR(7)                 | NOTNULL, UNIQUE     |             |
