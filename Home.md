Welcome to the spanish_job_market wiki!

## Components del grup:

- Antonio Milán Otero

## Descripció dels fitxers

La estructura del repositori es la següent:

```
.
├── data
│   ├── offers_dataset.csv
│   └── partial_datasets
│       ├── first_output.csv
│       ├── offers_2018-10-29.csv
│       ├── offers_2018-10-30.csv
│       ├── offers_2018-10-31.csv
│       ├── offers_2018-11-01.csv
│       ├── offers_2018-11-02.csv
│       ├── offers_2018-11-03.csv
│       ├── offers_2018-11-04.csv
│       └── offers_last_3_days.csv
├── docs
│   └── milan_practica1.pdf
├── environment.yml
├── images
│   ├── combined_map.png
│   └── short_run_3.png
├── LICENSE
├── README.md
└── src
    ├── commons.py
    ├── dataset_merge.py
    ├── jobs_extractor.py
    └── request_handler.py
```

La primera carpeta que trobem es la anomenada __data__, i en aquesta es troba el dataset creat, __offers_dataset.csv__. També trobem els diferents datasets parcials que hem utilitzat per tests i per crear el dataset final.

En la carpeta __docs__ trobem la memòria de la pràctica 1, en la que es dona respostes a les preguntes plantejades.

Seguidament trobem la carpeta __src__ en la qual tenim el codi utilitzat per a la creació del dataset.

A més d'aquestes carpetes tenim els fitxers de la llicència (__LICENSE__), __README.md__ i __environment.yml__. El primer conté la llicència utilitzada per al software creat en aquest projecte. El segon, es el fitxer que es mostrará a la plana principal del repositori i serveix també com a presentació del projecte.

L'últim fitxer, __environment.yml__, es un yml en el que s'ha exportat el conda environment utilitzat per al desenvolupament d'aquest projecte. Es pot fer ús d'ell utilitzant __Anaconda__. Si no està instal·lat, es pot installar següint les instruccions de la seva web: http://docs.anaconda.com/anaconda/install/

I després executar la següent comanda:

```shell
conda env create -f environment.yml
```

Si es vol executar el script utilitzat per a la creació del dataset, es pot fer de la següent manera. Un cop descarregat o clonat el repositori, creat i activat el conda environment (si es necessita), anar al directori __src__ i executar la següent comanda:

```shell
python jobs_extractor.py --help
```

Aquesta comanda mostrarà la ajuda sobre com s'ha d'executar aquest script. Hauria de mostrar-se en pantalla la següent informació:


```shell
(uoc) src ➤ python jobs_extractor.py -h                                                                                                                                                             git:master*
usage: jobs_extractor.py [-h] [-f FILENAME] [-wt WAIT_TIME]
                         [-nd NUMBER_OF_DAYS] [-td] [--testing]

Extract job offers.

optional arguments:
  -h, --help            show this help message and exit
  -f FILENAME, --filename FILENAME
                        Filename where data will be saved. The date will be
                        added at the end of it. This argument is optional, the
                        default value will be saved under the data directory
                        with the name: offers_XXXX-XX-XX.csv. Where XXXX-XX-XX
                        is the actual date.
  -wt WAIT_TIME, --wait_time WAIT_TIME
                        Time to wait between requests, used to prevent the
                        overload of the server. The default wait time is 5
                        seconds.
  -nd NUMBER_OF_DAYS, --number_of_days NUMBER_OF_DAYS
                        Set the number of days to collect data.
  -td, --today          Collect the data from today.
  --testing             Test with a limited number of pages.

```

Per últim, si volem combinar dos datasets, es pot fer de la següent manera:

```shell
(uoc) src ➤ python dataset_merge.py ../data/offers_2018-10-29.csv ../data/offers_2018-10-30.csv ../data/first_output.csv
```

Igual que abans, es pot consultar les opcions d'aquest script amb:

```shell
(uoc) src ➤ python dataset_merge.py -h                                                                                                                                                              git:master*
usage: dataset_merge.py [-h] dataset_1 dataset_2 output

Combine two datasets.

positional arguments:
  dataset_1   1st dataset to merge.
  dataset_2   2nd dataset to merge.
  output      Dataset combining the two inputs.

optional arguments:
  -h, --help  show this help message and exit

```

## Exemple d'execució

![alt text](https://github.com/amilan/spanish_job_market/blob/master/images/short_run_3.png)