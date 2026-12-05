# Commit

[Commit](https://commit.elfeel.me/) is a GitHub contribution graph designer. Draw across multiple years, save the design in your browser, and copy the generated Git commands. The optional `main.py` runner applies a schedule in a local repository.

## Run locally

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Container

```sh
docker build -t commit-site .
docker run --rm --read-only --cap-drop=ALL --security-opt=no-new-privileges -p 127.0.0.1:8080:8080 commit-site
```
