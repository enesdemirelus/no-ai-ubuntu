I will be using Firefox because it has a built-in feature to block AI:

1. Settings
2. AI Controls
3. Turn on Block AI Enhancements

I will also be using DuckDuckGo with AI turned off to avoid Google's AI Overviews.

Instead of the Firefox that comes with the setup, I will be using the .deb version directly from Mozilla, which is faster:

```bash
sudo snap remove firefox
sudo install -d -m 0755 /etc/apt/keyrings
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee /etc/apt/sources.list.d/mozilla.list
printf 'Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000\n' | sudo tee /etc/apt/preferences.d/mozilla
sudo apt update
sudo apt install -y --allow-downgrades firefox
```


