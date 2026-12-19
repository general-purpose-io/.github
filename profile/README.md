# general-purpose-io

**The components of the [ScrapyardIO framework](https://github.com/ScrapyardIO/framework), published as `gpio/*` packages.**

Every repository in this organization is a read-only split of one component of [ScrapyardIO/framework](https://github.com/ScrapyardIO/framework), written by its release process. Chip drivers and adapters require these packages so that they depend on a protocol and not on the whole framework.

## The components

| Package | What it holds |
|---|---|
| [`gpio/contracts`](https://github.com/general-purpose-io/contracts) | The interfaces everything else is written against |
| [`gpio/digital`](https://github.com/general-purpose-io/digital) | Digital pins |
| [`gpio/i2c`](https://github.com/general-purpose-io/i2c) | I2C |
| [`gpio/spi`](https://github.com/general-purpose-io/spi) | SPI |
| [`gpio/uart`](https://github.com/general-purpose-io/uart) | UART |
| [`gpio/pwm`](https://github.com/general-purpose-io/pwm) | PWM |
| [`gpio/integrated-circuits`](https://github.com/general-purpose-io/integrated-circuits) | What a chip driver is built from |
| [`gpio/memory`](https://github.com/general-purpose-io/memory) | Memory drivers for displays and shared memory |
| [`gpio/nuts-and-bolts`](https://github.com/general-purpose-io/nuts-and-bolts) | The shared support code |
| [`gpio/analog`](https://github.com/general-purpose-io/analog) | Analog input and output. Planned, not implemented yet |

Analog is planned as one more protocol like the others: your code reads and writes analog values, and whether they come from an ADC or DAC chip on an I2C bus or from a microcontroller bridge is the driver's business.

## Using them

An application installs the framework, which contains all of them:

```shell
composer require scrapyard-io/framework
```

A chip driver requires only what it uses, for example `gpio/contracts` and `gpio/integrated-circuits`. [Writing a chip driver](https://venusian.projectsaturnstudios.com/docs/scrapyard-io/digging-deeper/writing-a-chip-driver) and [writing an adapter](https://venusian.projectsaturnstudios.com/docs/scrapyard-io/digging-deeper/writing-an-adapter) show how.

## Changing a component

Issues and pull requests go to [ScrapyardIO/framework](https://github.com/ScrapyardIO/framework). The repositories here are written by the release process, so a pull request opened against one of them can't be merged.

## Where this sits

```
php-io-extensions             ext-posi, ext-chardev, ext-gpiod, ext-drm, ext-ftdi: 1:1 kernel and library calls
  → microscrap                scrapyard-linux and scrapyard-ftdi: the drivers for real hardware
    → ScrapyardIO             the framework: protocol managers, transports, circuits
      → DeptOfScrapyardRobotics   chip drivers
```

## Part of VenusianScrapyard

VenusianScrapyard is one PHP ecosystem for building software that isn't a website: desktop applications, games, embedded devices and AI tooling. It is spread over several organizations, each holding one layer.

**Framework**

- [VenusianPHP](https://github.com/VenusianPHP): the framework, its visual output, widget, web server and game engine packages, the installer and build tooling, and the docs
- [venusian-voyager](https://github.com/venusian-voyager): the framework's components, one read-only repository each
- [venusian-surface](https://github.com/venusian-surface): the visual output components, one read-only repository each
- [venusian-mariner](https://github.com/venusian-mariner): the web server's components, one read-only repository each
- [jovian-packages](https://github.com/jovian-packages): drivers that plug windowing toolkits, rendering engines, fonts, audio and video into the framework

**Hardware**

- [ScrapyardIO](https://github.com/ScrapyardIO): the GPIO framework: I2C, SPI, UART, digital pins and PWM behind one API
- [general-purpose-io](https://github.com/general-purpose-io): the GPIO framework's components, as `gpio/*` packages ← you are here
- [microscrap](https://github.com/microscrap): adapters that connect the GPIO framework to real hardware
- [DeptOfScrapyardRobotics](https://github.com/DeptOfScrapyardRobotics): chip drivers for displays, sensors, inputs and LEDs

**AI**

- [superconductor-mcp](https://github.com/superconductor-mcp): Model Context Protocol servers and clients for Venusian applications
- [superconductor-fabricate](https://github.com/superconductor-fabricate): Superconductor's components, one read-only repository each

**Native extensions**

- [php-io-extensions](https://github.com/php-io-extensions): PHP extensions that bind C libraries and kernel interfaces 1:1, usable with or without the framework

**Applications**

- [venusian-scrapyard-presents](https://github.com/venusian-scrapyard-presents): applications built with all of the above: Stargazer, Tetriminos and MCP Inspector

Documentation for all of it is at [venusian.projectsaturnstudios.com/docs](https://venusian.projectsaturnstudios.com/docs).
