# weave-edit

Edit tool extension for [weave](https://github.com/weave-agent/weave) — an event-driven coding agent framework.

## Fork & Customize

1. Fork this repo
2. Edit the extension implementation
3. Install your fork: `weave install github.com/<you>/weave-edit --name edit`

The `--name edit` ensures your fork shadows the official extension.

## Install

```bash
weave install github.com/weave-agent/weave-edit --name edit
```

## Development

```bash
git clone git@github.com:weave-agent/weave-edit.git
cd weave-edit

# Add temporary replace for local SDK (don't commit this)
echo 'replace github.com/weave-agent/weave => /path/to/local/weave' >> go.mod

go test ./...
```

## License

Same as the main weave project.
