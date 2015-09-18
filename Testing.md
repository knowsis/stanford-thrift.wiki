### Testing everything works

1. start the stanford-thrift server

    `./scripts/start_server.sh <port> <heap_size> <config>`

where

`<heap_size>` is 2G or higher
`<config>` is the path to the config file, usually `./scripts/config`

2. start one of the stanford clients, e.g. to start the python tokenizer

    `./scripts/tokenizer_client.py <server> <port> <path to file>`

where

`<path to file>` is the path to a file containing docs to tokenize, one doc per line

In case you get "ImportError: No module named corenlp", make sure you add:

`export PYTHONPATH=$PYTHONPATH:./build/thrift/py/knowsis`

