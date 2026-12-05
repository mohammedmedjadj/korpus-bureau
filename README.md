# Korpus pour Windows

**Korpus**, l'app de révision du lycée : tout ton programme, tes révisions, ton organisation et ton orientation dans une seule app. Gratuite, sans publicité, de la Seconde à la Terminale.

Korpus marche aussi dans n'importe quel navigateur, sans rien installer : [korpus.study](https://korpus.study).

## Installation sur Windows

1. Télécharge **`Korpus.exe`** depuis la [dernière version](https://github.com/mohammedmedjadj/korpus-bureau/releases/latest) — ou depuis [korpus.study](https://korpus.study), section « Télécharger », bouton « Télécharger le .exe ». C'est le même fichier.
2. Lance le fichier téléchargé.
3. Windows peut afficher un avertissement (« Windows a protégé votre ordinateur ») : clique sur « Informations complémentaires » puis « Exécuter quand même ».
4. Ouvre Korpus et choisis « Je suis élève ».

Windows 10 et 11, 64 bits. L'app se met à jour toute seule.

### Pourquoi cet avertissement ?

Korpus est gratuit et n'a pas de budget. Un certificat de signature, qui fait disparaître l'avertissement, se paie chaque année. Windows prévient donc pour tout programme qu'il ne connaît pas encore : ça ne veut pas dire que le fichier est dangereux, seulement qu'il n'est pas signé. Tu peux vérifier toi-même que tu as bien le bon fichier (voir plus bas).

### Vérifier le fichier (facultatif)

Chaque version publie l'empreinte SHA-256 de `Korpus.exe`, dans ses notes et dans le fichier `Korpus.exe.sha256`. Si une seule lettre du fichier change, l'empreinte change.

1. Ouvre le dossier où se trouve `Korpus.exe` (en général « Téléchargements »).
2. Clic droit dans le dossier, puis « Ouvrir dans le Terminal » (ou tape `powershell` dans la barre d'adresse du dossier, puis Entrée).
3. Tape :

   ```powershell
   Get-FileHash .\Korpus.exe -Algorithm SHA256
   ```

4. Compare la suite de chiffres et de lettres affichée à celle de la version. Majuscules ou minuscules, peu importe : elles doivent être identiques. Si elles diffèrent, ne lance pas le fichier et télécharge-le de nouveau depuis cette page.

### Si Windows bloque sans bouton « Exécuter quand même »

Deux cas connus :

- **Le contrôle intelligent des applications** (« Smart App Control », sur certains Windows 11) bloque les programmes non signés, sans proposer de les lancer quand même. Il ne se désactive pas pour un seul programme.
- **Les ordinateurs gérés par un lycée ou une entreprise** interdisent souvent d'installer quoi que ce soit.

Dans ces deux cas, ne cherche pas à contourner le blocage : utilise Korpus dans le navigateur, sur [korpus.study](https://korpus.study). C'est la même app, avec les mêmes fonctionnalités.

### Bientôt sur le Microsoft Store

Une version Microsoft Store est en préparation. Elle s'installera sans aucun avertissement, y compris là où le contrôle intelligent des applications est activé.

## Ce dépôt

Ce dépôt ne contient que les installateurs de Korpus pour Windows. Chaque version est construite et publiée automatiquement, avec son empreinte SHA-256.
