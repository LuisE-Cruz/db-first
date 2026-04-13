Modellizzare la struttura di una tabella per memorizzare tutti i dati riguardanti delle auto usate messe in vendita da un concessionario

-id (PK BIGINT AI UNIQUE NOTNULL ) INDEX
-vin (char(17) NOTNULL UNIQUE)
-car_brand (VARCHAR(30) NOTNULL) 
-car_model (VARCHAR(50) NOTNULL) 
-engine (VARCHAR(50) NOTNULL)
-seating_capacity (TINYINT DEFAULT(5))
-emisison_class (VARCHAR(10) NOTNULL)
-car_img ( VARCHAR(255) DEFAULT (PLACHEHOLDER.jpg) )
-car_description (TEXT NULL)
-color (VARCHAR(20) NULL)
-production_year (YEAR NOTNULL)
-mileage (MEDIUMINT NOTNULL)
-last_inspection (DATE NULL)
-price (DECIMAL(10,2) NOTNULL)
-position ( VARCHAR(10) NULL)