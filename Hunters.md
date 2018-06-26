# Hunters and Gatherers

Gathers enrich the data (geo, cc, asn), hunters “pile on more data” (eg: take a url and generate an fqdn, ip, etc.. all with lower confidence values of course).

As you query- you’ll see more and more results as they come in. easy to test and see with the openphish feed, where it’s taking lots of urls and turning them into ip addresses over time. (hint: use the —itype|—provider|—tags combo to see the differing datasets as they get generated).

# Building

To build a new hunter/gatherer, follow these examples:

* https://github.com/csirtgadgets/verbose-robot/tree/master/cif/gatherer
* https://github.com/csirtgadgets/verbose-robot/tree/master/cif/hunter

and drop them into the cif.hunter namespace, when you restart cif-router it will automatically load these into the pipeline.

# Example

This is an example of taking URLs and converting them to FQDNs

```python
import logging, arrow
from csirtg_indicator import Indicator, resolve_itype
from urllib.parse import urlparse


logger = logging.getLogger('cif_hunter')


def process(i):
    if i.itype != 'url':
        return

    u = urlparse(i.indicator)
    if not u.hostname:
        return

    try:
        resolve_itype(u.hostname)
    except TypeError as e:
        logger.error(u.hostname)
        logger.error(e)
        return

    fqdn = Indicator(**i.__dict__())
    fqdn.lasttime = arrow.utcnow()
    fqdn.indicator = u.hostname
    fqdn.itype = 'fqdn'
    fqdn.confidence = 2
    fqdn.rdata = i.indicator
    fqdn.probability = 0

    return fqdn
```

# Example

This example takes FQDNs and hunts down their nameserver.

```python
from dns.resolver import Timeout
import arrow

from csirtg_indicator import resolve_itype
from cifsdk.utils.network import resolve_ns
from csirtg_indicator import Indicator
import os
ENABLED = os.getenv('CIF_HUNTER_ADVANCED', False)


def process(i):
    return
    if not ENABLED:
        return

    if i.itype != 'fqdn':
        return

    if 'search' in i.tags:
        return

    try:
        r = resolve_ns(i.indicator)
        if not r:
            return
    except Timeout:
        return

    rv = []

    for rr in r:
        if str(rr).rstrip('.') in ["", 'localhost']:
            continue

        ip = Indicator(**i.__dict__())
        ip.probability = 0
        ip.indicator = str(rr)
        ip.lasttime = arrow.utcnow()

        try:
            resolve_itype(ip.indicator)
        except:
            continue

        ip.itype = 'ipv4'
        ip.rdata = i.indicator
        ip.confidence = 0
        rv.append(ip)

    return rv
```

ref:

https://groups.google.com/forum/#!topic/ci-framework/5xX7lTi4dZg