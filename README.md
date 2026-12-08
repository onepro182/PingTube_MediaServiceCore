# PingTube_MediaServiceCore

Fork de https://github.com/yuliskov/MediaServiceCore (licence MIT conservee) utilise par PingTube (https://github.com/onepro182/PingTube_TV).

Difference avec l'amont : `VideoInfoService.needMoreSubtitles()` renvoie toujours false, pour supprimer l'appel WEB supplementaire avant la lecture (plus rapide sur Android TV anciennes).

Resynchronisation : `git fetch https://github.com/yuliskov/MediaServiceCore master`, fusionner, puis refaire la modification ci-dessus si elle est ecrasee, pousser, et mettre a jour le pointeur du sous-module dans PingTube_TV.

---

## Unofficial Java api for YouTube