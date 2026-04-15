# python-yeelight

[![CI](https://github.com/atom2ueki/python-yeelight/actions/workflows/ci.yml/badge.svg)](https://github.com/atom2ueki/python-yeelight/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/yeelight.svg)](https://pypi.python.org/pypi/yeelight)
[![Documentation Status](https://readthedocs.org/projects/yeelight/badge/?version=stable)](http://yeelight.readthedocs.io/en/stable/?badge=stable)

`yeelight` is a simple Python library that allows you to control YeeLight WiFi RGB LED
bulbs through your LAN.

For a command-line utility that uses this library, see
[yeecli](https://gitlab.com/stavros/yeecli).

## Installation

```bash
pip install yeelight
```

## Usage

First enable "LAN Control" on your bulb through the YeeLight app. Then:

```python
>>> from yeelight import Bulb
>>> bulb = Bulb("192.168.0.5")
>>> bulb.turn_on()
```

Refer to the rest of [the documentation](https://yeelight.readthedocs.io/en/stable/) for
more details.

The library also contains an asyncio interface via `AsyncBulb`.

## Supported Devices

See [the documentation](https://yeelight.readthedocs.io/en/stable/devices.html) for a list of supported devices.

## Contributing

This project uses [uv](https://docs.astral.sh/uv/) for dependency management.

```bash
# Install all dependencies
uv sync --all-groups

# Install pre-commit hooks
uv run pre-commit install

# Run linting
uv run pre-commit run -a

# Run tests
uv run pytest
```

## License

`yeelight` is distributed under the BSD license.
