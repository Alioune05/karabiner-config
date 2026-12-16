# karabiner-config

Ma config Karabiner-Elements. Le layout change selon le clavier sur lequel on tape :

- Logitech (AZERTY) : French - PC
- Clavier interne du Mac et Magic Keyboard : US

## Installation

```sh
git clone git@github.com:Alioune05/karabiner-config.git ~/perso/karabiner-config
mv ~/.config/karabiner ~/.config/karabiner.bak
ln -s ~/perso/karabiner-config ~/.config/karabiner
launchctl kickstart -k gui/$(id -u)/org.pqrs.service.agent.Karabiner-Console-User-Server-v3
```

Prérequis : la disposition French - PC doit être activée dans Réglages Système > Clavier > Méthodes de saisie.
