# Pranali

![GitHub License](https://img.shields.io/github/license/Vaastav-Technologies/pranali-py)

**REST-style verbs for local apps and data. No port, no network, and it works with pipes.**

Pranali (प्रणाली, Sanskrit for "channel") lets a program on your computer answer `get`, `patch` and `delete` requests over a local socket. This is the Python library: decorate a function and it becomes a resource that other local programs can use.

**`lrq` is Pranali's command-line program.** The name is short for "local request". The project and the Python package are called `pranali`; the command you type is `lrq`:

```bash
lrq get shop/orders/42
```

> [!WARNING]
> **Status: planning.** Nothing is released yet. This README describes the intended design, and names, flags and behaviour may change. Feedback is welcome in the [issues](https://github.com/Vaastav-Technologies/pranali-py/issues).

---

## 💡 Why

Plenty of data already lives on your own machine, in databases, files and running apps. Each source has its own client, flags and output format, so combining them means writing glue code.

REST solved this for the web with a few verbs that work on any resource. Pranali brings the same idea to local programs:

* **One interface:** the same verbs and paths, whatever is behind them.
* **Made for pipes:** data goes to `stdout` and errors go to `stderr`, so `cut`, `sort`, `awk` and `jq` work as usual.
* **Local by design:** apps listen on a Unix domain socket, or a named pipe on Windows. No TCP port is opened.
* **Familiar to write:** if you know Flask or FastAPI, you already know the decorators.

---

## 🚀 Quick look

Create an app:

```python
from pranali import App, NotFound

app = App("shop")

orders = {42: {"id": 42, "status": "pending"}}


def find_order(id: int) -> dict:
    if id not in orders:
        raise NotFound(f"no order {id}")
    return orders[id]


@app.get("/orders")
def list_orders() -> list[dict]:
    return list(orders.values())


@app.get("/orders/{id}")
def get_order(id: int) -> dict:
    return find_order(id)


@app.patch("/orders/{id}")
def update_order(id: int, body: dict) -> dict:
    order = find_order(id)
    order.update(body)
    return order


@app.delete("/orders/{id}")
def delete_order(id: int) -> None:
    find_order(id)
    del orders[id]


if __name__ == "__main__":
    app.run()
```

While it is running, call it from any terminal with `lrq`:

```bash
# One record, as JSON
lrq get shop/orders/42

# A table, as tab-separated values
lrq get shop/orders | cut -f2 | sort

# Pipe a change in
echo '{"status": "paid"}' | lrq patch shop/orders/42

# Remove a record
lrq delete shop/orders/42
```

The first part of the path (`shop`) is the app's name. The rest is matched against its routes. Raising `NotFound` tells the caller that the record doesn't exist, while any other unhandled exception counts as a failure in the app.

---

## 📦 Installation

Once the first version is released:

```bash
pip install pranali
```

Python 3.12 or newer is required.

---

## 📖 How it behaves

### Output formats

| Result | Default format |
|---|---|
| A table (a list of flat records) | TSV |
| A single record, or nested data | JSON |

Use `--format json` or `--format tsv` to choose one yourself.

In TSV output, special characters inside a value are escaped so that columns never shift:

| Character | Written as |
|---|---|
| Tab | `\t` |
| New line | `\n` |
| Backslash | `\\` |

### Exit codes

| Code | Meaning | HTTP equivalent |
|---|---|---|
| `0` | Success | 2xx |
| `4` | The request was wrong, for example the record doesn't exist | 4xx |
| `5` | The app failed | 5xx |

### Batch mode

Starting a process for every request is slow when there are thousands of them. With `--batch`, `lrq` stays running, reads one request per line from `stdin` and answers them in order, much like `git cat-file --batch`.

```bash
printf 'get shop/orders/42\nget shop/orders/99\n' | lrq --batch
```

Each answer has a status line and headers, so the reader knows whether it worked and where it ends. When the length isn't known in advance, the body uses HTTP chunked encoding, so the reader can still tell where it ends and nothing in the data needs escaping.

How to send a request that carries a body, such as `patch`, in batch mode is still being designed.

### Protocol

Apps speak plain HTTP over the local socket, so existing HTTP tools and libraries can talk to them too.

### Access

The socket's file permissions decide who can call an app. By default, only the user who started it can.

---

## 🗺️ Roadmap

* [ ] Core: routing, the local socket and output formatting
* [ ] Decorators for `get`, `patch` and `delete`
* [ ] Built-in adapters for files and SQLite
* [ ] Batch mode
* [ ] Windows named pipes
* [ ] More adapters, starting with PostgreSQL and Git
* [ ] Libraries for other languages, including Rust, Java and JavaScript

---

## 🤝 Contributing

The design is still open, so this is a good time to influence it. Open an [issue](https://github.com/Vaastav-Technologies/pranali-py/issues) to suggest an adapter, question a decision or describe how you would use Pranali.

---

## 📄 Licence

[Apache 2.0](LICENSE)

Made by [Vaastav Technologies](https://github.com/Vaastav-Technologies).
