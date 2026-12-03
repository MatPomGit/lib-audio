# Odbiorcy

- lib-exp: bodźce dźwiękowe i synchronizacja markerów, status **PROPOSED**.
- ARC-Neuro i ARC-XR: analiza mowy i prosodii w eksperymentach, status **PROPOSED**.
- lib-vlm/audio: przygotowanie zgodnych payloadów, bez wymuszania wspólnego runtime, status **PROPOSED**.

`app-regulation-mobile @ 4023becd6dac1ea7c0a5413c25f171266f1c22fb` używa JAR `lib-audio-stereo @ 2d2f9c794ac2393f698ad88ba26a89e7e1d3e6a3` w wariancie bilateralnym. [CI Android](https://github.com/MatPomGit/app-regulation-mobile/actions/runs/46293574242) potwierdza budowę i testy na tym przypięciu. Wynik nie obejmuje fizycznego toru audio, Pythonowego PCM ani funkcji mowy.
