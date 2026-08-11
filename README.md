# GCN Notice Parser

`gcn-notice-parser` is a Python 3.11+ package for parsing GCN Kafka messages or raw notice bytes into Pydantic models with named, typed fields.

## Installation

The package is on [PyPI](https://pypi.org/project/gcn-notice-parser/), you can install it with:

```shell
pip install gcn-notice-parser
```

Live Kafka examples also need `gcn-kafka`:

```shell
pip install gcn-notice-parser gcn-kafka
```

## Quickstart

### Parse Live GCN Messages

```python
from gcn_kafka import Consumer

from gcn_notice_parser import ParseError
from gcn_notice_parser import parse
from gcn_notice_parser import supported_topics

consumer = Consumer(
    # fill blanks with your GCN credentials
    client_id="...",
    client_secret="...",
    config={"auto.offset.reset": "earliest"},
)
consumer.subscribe(supported_topics())

while True:
    for message in consumer.consume(timeout=1):
        try:
            notice = parse(message)
        except ParseError as exc:
            print(f"Failed to parse {message.topic()}: {exc}")
            continue

        print(f"{message.topic()}: {type(notice).__name__}")
        print(notice)
```

### Parse Selected Topics

Subscribe to selected topics when you know which notice family you want.
This example listens for Fermi GBM final-position and ground-position notices and prints the burst position.

```python
from gcn_kafka import Consumer

from gcn_notice_parser import Topic
from gcn_notice_parser import parse

consumer = Consumer(
    # fill blanks with your GCN credentials
    client_id="...",
    client_secret="...",
    config={"auto.offset.reset": "earliest"},
)
consumer.subscribe([Topic.FERMI_GBM_FIN_POS, Topic.FERMI_GBM_GND_POS])

while True:
    for message in consumer.consume(timeout=1):
        notice = parse(message)

        print(f"RA: {notice.ra} deg")
        print(f"Dec: {notice.dec} deg")
        print(f"Error radius: {notice.error_radius} deg")
```

### Mission-specific parsers

Use a mission-specific parser when you know the notice type in advance.
This is useful when parsing a notice stored on disk.

```python
from pathlib import Path

from gcn_notice_parser.fermi import parse_fermi_gbm_fin_pos

notice = parse_fermi_gbm_fin_pos(Path("fermi_gbm_fin_pos.xml").read_bytes())

print(f"RA: {notice.ra} deg")
print(f"Dec: {notice.dec} deg")
print(f"Error radius: {notice.error_radius} deg")
```


### Supported Topics

Currently supported GCN topics are:

```text
gcn.classic.voevent.FERMI_GBM_ALERT
gcn.classic.voevent.FERMI_GBM_FIN_POS
gcn.classic.voevent.FERMI_GBM_FLT_POS
gcn.classic.voevent.FERMI_GBM_GND_POS
gcn.classic.voevent.FERMI_LAT_OFFLINE
gcn.classic.voevent.FERMI_LAT_POS_DIAG
gcn.classic.voevent.FERMI_LAT_POS_INI
gcn.classic.voevent.FERMI_LAT_POS_UPD
gcn.notices.svom.voevent.grm
gcn.notices.svom.voevent.eclairs
gcn.notices.svom.voevent.mxt
gcn.notices.einstein_probe.wxt.alert
```

More will come.
In need of a specific parser? Consider sending a PR, or asking in the [discussion](https://github.com/peppedilillo/gcn-notice-parser/discussions) section.

## Documentation

Looking for parse notices schema? For this and more, check out the [documentation](https://peppedilillo.github.io/gcn-notice-parser/).
