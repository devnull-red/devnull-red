# acme-cli

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Built with Go](https://img.shields.io/badge/built%20with-Go-informational.svg)

Una herramienta de línea de comandos que valida los archivos de configuración de infraestructura antes de que lleguen a CI.

## Table of contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Running the tests](#running-the-tests)
- [Contributing](#contributing)
- [License](#license)

## Features

- Valida la configuración en YAML y JSON
- Funciona sin conexión ni llamadas de red
- Se distribuye como un único binario estático

## Prerequisites

- Go 1.21 or later

## Installation

```bash
git clone https://github.com/acme/acme-cli.git
cd acme-cli
go build ./...
```

## Usage

Run the command:

```bash
acme-cli check ./deploy/config.yml
```

## Running the tests

```bash
go test ./...
```

## Contributing

Pull requests are welcome. Open an issue first for anything larger than a small fix, so we can agree on the approach. Run the tests before you push.

## License

Released under the MIT license. See the `LICENSE` file for details.
