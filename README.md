# Product service tests

IBM Introduction to TDD/BDD coursework. The project pairs API and model tests with behavior scenarios for the product service.

| Layer | Entry point |
| --- | --- |
| Data model | [Model tests](tests/test_models.py) |
| HTTP interface | [Routes](service/routes.py) and [route tests](tests/test_routes.py) |
| User behavior | [Product scenarios](features/products.feature) and [step definitions](features/steps) |

## Setup

After entering the lab environment you will need to run the `setup.sh` script in the `./bin` folder to install the prerequisite software.

```bash
bash bin/setup.sh
```

Then you must exit the shell and start a new one for the Python virtual environment to be activated.

```bash
exit
```

## License

Licensed under the Apache License. See [LICENSE](/LICENSE)

## Author

John Rofrano, Senior Technical Staff Member, DevOps Champion, @ IBM Research

## <h3 align="center"> © IBM Corporation 2023. All rights reserved. <h3/>
