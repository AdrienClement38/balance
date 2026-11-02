# Pesée bloquée sur Android — journal d'enquête

> **État au 2026-10-02 : NON RÉSOLU.** Fonctionne sur PC (Windows/Chrome), échoue sur
> téléphone Android. Ce document existe pour qu'on ne refasse pas trois fois les mêmes
> hypothèses : chacune de celles listées plus bas a été **réfutée par une preuve**.
>
> **2026-11-01 : une pesée a abouti sur le téléphone**, la première depuis la panne ; une
> seconde, lancée juste après, a échoué. Voir « Retour terrain du 2026-11-01 ».

## Symptôme

La balance est trouvée et connectée, les services et caractéristiques sont découverts,
puis `startNotifications()` **n'aboutit jamais** — ni succès, ni erreur. Aucune trame
n'arrive. Le même appareil et le même code fonctionnent sur PC.

Élément de contexte capital : **ça fonctionnait sur ce même téléphone.** Rien n'a été
modifié côté app ni côté balance ; la panne est apparue après plusieurs semaines sans
utilisation (voyage). Chrome et Android se mettent à jour seuls dans l'intervalle.

## Ce qui est ÉTABLI (journal de terrain)

```
0ms    Appareil choisi dans le sélecteur : FitTrack.
3386ms Services : 0xffb0
3387ms   0xffb0 → 0xffb1 (writeSR), 0xffb2 (notify), 0xffb3 (notify/writeSR)
3388ms   descripteurs de 0xffb2 : 0x2901, 0x2902
3389ms   descripteurs de 0xffb3 : 0x2901, 0x2902
9390ms Notifications REFUSÉES sur 0xffb2 : délai dépassé (6 s) [lien encore actif]
```

- Un seul service exposé : `0xffb0` (protocole « AC » de la FitTrack Dara).
- Le **CCCD (`0x2902`) existe** sur les deux caractéristiques notifiables.
- La lecture des descripteurs **aboutit en 1 ms** : la pile GATT fonctionne.
- Le lien reste **actif** pendant l'échec : la balance ne se déconnecte pas.
- Seule l'activation des notifications reste en suspens.

## Retour terrain du 2026-11-01

Après des semaines sans essai, une pesée a **abouti** sur le téléphone. Une seconde, lancée
**juste après**, a de nouveau échoué ; son diagnostic n'a pas été relevé.

La panne n'est donc pas permanente sur ce téléphone, et l'échec a suivi une pesée réussie :
ça va dans le sens de la piste 1 ci-dessous (relancée aussitôt, la balance affichait encore
le résultat précédent, hors mesure active).

Test demandé : (1) après une pesée, descendre, attendre que l'écran de la balance s'éteigne,
remonter, relancer ; (2) relancer pendant qu'elle affiche encore le résultat, puis copier le
Diagnostic.

Ajouté le même jour : le bouton « Repartir de zéro » (lien coupé, balance oubliée dans l'app
et dans Chrome par `forget()`). Rechoisir la balance dans la liste a déjà échoué (tableau
ci-dessous) : c'est un outil de test demandé par l'utilisateur, pas une explication. Son
message rappelle les deux gestes qu'une page web ne peut pas faire : couper et rallumer le
Bluetooth du téléphone, attendre que la balance s'éteigne.

## Hypothèses RÉFUTÉES — ne pas y revenir

| Hypothèse | Ce qui l'a tuée |
| --- | --- |
| Mauvaise caractéristique choisie (ordre de `getCharacteristics()`) | Les **deux** (`0xffb2` et `0xffb3`) échouent. |
| Conflit d'appairage Android / app FitTrack ouverte | La balance n'est appairée **nulle part** — ni PC, ni téléphone. |
| Autorisation Bluetooth persistante périmée (`getDevices()`) | Le log dit « Appareil choisi dans le **sélecteur** » : autorisation fraîche, même échec. Effacer les données du site n'a rien changé. |
| Descripteur CCCD absent | `0x2902` est présent sur les deux, et lisible. |
| Balance endormie / déconnectée | `[lien encore actif]` au moment de l'échec. |
| Régression de l'app | La panne précède les modifications ; et le PC, sur le même code, fonctionne. |

## Bugs réels trouvés en chemin (corrigés)

Aucun n'a résolu le symptôme, mais tous faussaient le diagnostic :

1. **Listener posé APRÈS `startNotifications()`** — un abonnement qui aboutit tardivement
   est actif côté pile, mais l'app n'écoute pas encore : les trames étaient jetées. Le
   listener est désormais posé avant.
2. **`Promise.race` n'annule pas l'opération GATT** — l'écriture du descripteur reste en
   tête de file. Enchaîner sur la caractéristique suivante la condamnait et doublait
   l'attente (les fameux 8 s + 8 s).
3. **Objets invalidés après reconnexion** — `InvalidStateError: Characteristic is no
   longer valid. Remember to retrieve the characteristic again after reconnecting`. On
   réutilisait d'anciens objets, donc `0xffb3` n'était jamais réellement essayée. On
   raisonne maintenant sur les UUID et on redécouvre tout après chaque reconnexion.
4. Caractéristique d'écriture prise hors du service des notifications.

## Pistes NON encore épuisées

1. **La balance n'autoriserait l'abonnement que pendant une mesure active.** Monter sur
   la balance **avant** de lancer la pesée, pieds posés. Expliquerait l'écart PC/mobile
   si l'enchaînement y diffère. ← la plus probable à ce jour
2. **`0xffb3` n'a jamais eu de vraie chance** (bug 3 ci-dessus, corrigé depuis). À
   retester : elle porte `notify/writeSR` là où `0xffb2` n'a que `notify`.
3. **Aucune écriture n'est jamais envoyée en protocole AC.** `safeWrite` n'est atteignable
   que depuis les branches QN (`0x12` / `0x14`), inatteignables sur la Dara. Un octet de
   réveil sur `0xffb1` avant l'abonnement pourrait être attendu par le firmware.
4. **Comparer les deux plateformes** : lancer le diagnostic sur PC et comparer ligne à
   ligne avec celui du téléphone (durée de découverte, ordre, descripteurs).
5. Version de Chrome Android — relever le numéro, et tester un autre navigateur
   compatible Web Bluetooth (Edge, Opera) pour isoler le moteur.

## Comment lire le diagnostic

Le panneau « Diagnostic » sous le bouton de pesée journalise, dans l'ordre : l'origine de
l'appareil (sélecteur ou autorisation persistante), les services, les caractéristiques
**avec leurs propriétés**, leurs **descripteurs**, puis chaque tentative d'abonnement avec
le nom de l'erreur et l'**état du lien**. Depuis le 2026-11-01, il note aussi les
déconnexions de la balance et, pour une pesée relancée, le temps écoulé depuis la précédente. Le bouton « Copier » met tout dans le presse-papier.

C'est ce journal qui a permis de réfuter les hypothèses ci-dessus — toujours le demander
avant de formuler une explication.
