# Restore

Machine neuve sous Windows : ouvrir PowerShell et taper

    irm gutslfo.github.io/restore | iex

Connexion GitHub (mot de passe + 2FA) demandée en cours de route. Tout le reste se réinstalle seul.
Si winget est trop vieux (image usine), le script le répare ou télécharge Git et GitHub CLI directement.

Ensuite, les applications :

    powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.claude\restore\apps.ps1"
