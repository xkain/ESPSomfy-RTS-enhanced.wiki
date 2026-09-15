[← Sommaire](home.md)

# Événements

L'intégration publie un événement sur le bus de Home Assistant à **chaque commande RTS
observée**, y compris celles émises par une télécommande physique ou depuis l'interface
web d'ESPSomfy-RTS.

C'est le moyen de réagir à ce qui se passe **en dehors** de Home Assistant : quelqu'un
appuie sur la télécommande du salon, et une automatisation peut enchaîner sur autre
chose.

Type d'événement : **`espsomfy-rts_event`**

---

## Charge utile

| Champ | Contenu |
|---|---|
| `entity_id` | l'entité `cover` concernée |
| `event_key` | toujours `shadeCommand` |
| `name` | nom de l'équipement tel que configuré dans ESPSomfy-RTS |
| `command` | la commande RTS : `Up`, `Down`, `My`, `Prog`… |
| `source` | origine de la commande, voir ci-dessous |
| `remote_address` | adresse de la télécommande virtuelle de l'équipement |
| `source_address` | adresse de l'émetteur réel de la commande |
| `timestamp` | horodatage Unix |

### Valeurs de `source`

| Valeur | Signification |
|---|---|
| `internal` | commande émise par ESPSomfy-RTS lui-même : Home Assistant, interface web, MQTT, planificateur |
| `remote` | trame captée en radio, émise par une télécommande physique appairée |
| `group` | commande reçue par l'équipement au titre d'un groupe dont il fait partie |

C'est le champ qui permet de distinguer « j'ai fermé le volet depuis Home Assistant » de
« quelqu'un a fermé le volet depuis la télécommande du salon ». Filtrer sur
`source: remote` évite les boucles d'automatisation.

---

## Déclencheur

```yaml
triggers:
  - trigger: event
    event_type: espsomfy-rts_event
    event_data:
      source: remote
      command: My
```

Le filtrage par `event_data` est un filtrage exact. Pour cibler un équipement précis,
ajoute une condition sur `entity_id` plutôt qu'un filtre supplémentaire — c'est plus
lisible et ça reste vrai si tu renommes l'équipement dans ESPSomfy-RTS :

```yaml
conditions:
  - condition: template
    value_template: "{{ trigger.event.data.entity_id == 'cover.salon' }}"
```

## Lire les valeurs de l'événement

Dans les actions d'une automatisation déclenchée par cet événement, tous les champs sont
accessibles sous `trigger.event.data` :

```jinja
{{ trigger.event.data.command }}
{{ trigger.event.data.name }}
{{ trigger.event.data.source }}
{{ trigger.event.data.entity_id }}
{{ trigger.event.data.source_address }}
{{ trigger.event.data.timestamp | timestamp_custom('%H:%M:%S') }}
```

Un message de notification complet, par exemple :

```yaml
actions:
  - action: notify.persistent_notification
    data:
      message: >
        {{ trigger.event.data.name }} a reçu la commande
        {{ trigger.event.data.command }}
        ({{ 'télécommande' if trigger.event.data.source == 'remote' else 'Home Assistant' }})
        à {{ trigger.event.data.timestamp | timestamp_custom('%H:%M:%S') }}
```

## Observer le bus

Pour découvrir les événements réellement émis par votre installation :
**Outils de développement → Événements**, puis écoute le type `espsomfy-rts_event` et
actionne une télécommande.

C'est la façon la plus rapide de relever les `remote_address` et `source_address` de vos
télécommandes physiques, si tu veux distinguer laquelle a servi.

---

| [← Attributs en template](attributs.md) | [Sommaire](home.md) | [Recettes d'automatisation →](automatisations.md) |
|---|---|---|
