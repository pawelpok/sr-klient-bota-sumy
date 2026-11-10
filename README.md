# sr-klient-bota-sumy

Publiczny manifest wersji i sum SHA-256 programu klienta bota Silva Rerum. Bez kodu aplikacji.

Pakiet pobierasz ze strony SR, a sumę sprawdzasz tutaj, w innym kanale niż ten, który oddaje pakiet.

```
curl -fLO https://silvarerum.app/klient-bota/1.0.0/sr-klient-bota-1.0.0.tar
echo "9f914093303a278cd3eae86fab434bb873a95546a99a302dae89578026c7d7fd  sr-klient-bota-1.0.0.tar" | sha256sum -c
```

Jeśli suma się nie zgadza, nie uruchamiaj pakietu. Lista wszystkich wersji: `manifest.json`. Wpisy tylko dopisujemy, starych nie zmieniamy.
