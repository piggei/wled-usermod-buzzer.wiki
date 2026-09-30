# GitHub Wiki source

This directory is the GitHub Wiki source set for `piggei/wled-usermod-buzzer`, baseline **v0.1.0-rc.4**.

To publish it after enabling the repository Wiki:

```bash
git clone https://github.com/piggei/wled-usermod-buzzer.wiki.git
rsync -a --delete /path/to/this/wiki/ wled-usermod-buzzer.wiki/
cd wled-usermod-buzzer.wiki
git add .
git commit -m "Add v0.1.0-rc.4 wiki"
git push
```

If the Wiki repository does not exist yet, create the first Wiki page from GitHub once, then clone the `.wiki.git` repository.
