practica1Tipologia

└───practica1

    │   cocacola.csv

    │

    └───practica1

        │   .gitignore

        │   scrapy.cfg -> Configuración basica del proyecto de scrapy

        │

        └───practica1

            │   items.py

            │   middlewares.py -> Middleware por defecto que captura las peticiones intermedias.

            │   pipelines.py

            │   run.py -> Ejecutable para modo bash del crawler

            │   settings.py -> Configuración interna del Bot.

            │   __init__.py

            │

            └───spiders

                    youtube.py -> Crawler que captura la busqueda indicada en `self.textToSearch`

                    __init__.py

