Following [new theme migration #618](https://github.com/geokrety/geokrety-website/issues/618), here is @boly38 review of [new-theme staging](https://new-theme.staging.geokrety.org/)

## Issues created

directly:
- negative cases - 4xx error page [#734](https://github.com/geokrety/geokrety-website/issues/734)
- log a geokret (move) - form - log date [#740](https://github.com/geokrety/geokrety-website/issues/740)
- log a geokret (move) - form - log comment limit - 500 [#741](https://github.com/geokrety/geokrety-website/issues/741)
- geokrety details - update comment - add big image - load forever [#742](https://github.com/geokrety/geokrety-website/issues/742)

## GK home page

### ✅ (minor translation) tracking code
`Veuillez entrer son Tracking Code ici :` > `Saisir le Tracking Code ici :` in order to avoid cariage return ?
![image](https://user-images.githubusercontent.com/3100576/175016683-c3386afa-229d-4066-962d-6e7ed439f48e.png)

_Kumy Comment_ >> This is related to translation, I suggest you to directly fix it at https://crowdin.geokrety.org

_Boly38 Comment_ >> ok 👍  - crowdin updated

## GK (new) move page

### ✔️ (minor data) - Tracking code helper

![image](https://user-images.githubusercontent.com/3100576/175015910-2f6bd576-3b91-47fe-8949-3363d80d2b1f.png)
- helper popin example is a real geokrety tracking code : is that wanted?

_Kumy Comment_ >> Ignored: Yes this is expected :) 1. I plan to automatically attribute an award for those who log it. 2. I thought there was an existing issue for that: Add an option to only allow "discover" and "comments" (I think that was a suggestion from @Lineflyer

_Boly38 Comment_ >> ok 👍  - nothing to do - existing issue may be "car" type and side updates [#465](https://github.com/geokrety/geokrety-website/issues/465)

### ✅ (minor user experience) Move a geokrety - where is submit buttons?

Submit button is by default hidden in last section "Données supplémentaires": not visible for a non initied used
![image](https://user-images.githubusercontent.com/3100576/175016435-badb417a-94c8-4d8d-90a2-447907982127.png)

I would say it would be great to 
- either open this section in default view
- or move submit button out of section at the bottom

but user may have to follow "next button": ok 


_Kumy Comment_ >> createAnIssuePlease: In the past I've tested both, I really disliked the first option, I'm ok for the second :)


that's give me in trouble to follow the steps: maybe set a step number / total in section title to represent the fact that we are in progress and have to enter more information to submit ?
- 1/4 - Objet voyageur (GeoKret)
- 2/4 Type de signalement
...

_Kumy Comment_ >> createAnIssuePlease: :+1: 

_Boly38 Comment_ >> ok 👍  - issue created [#731](https://github.com/geokrety/geokrety-website/issues/731)

### ✅ (minor user experience) invalid tracking code
After setting an invalid tracking code, the "next" button is enable and move me to the next step: is that wanted?

 expect to get an error or a disable button.

_Kumy Comment_ >> cannotreproduce/createAnIssuePlease: Really you don't see any error at all? The automatic validation is done when hitting the 6th character or when leaving the field or click the looking glass icon. I've just tested and I don't see the problem you are describing. Could you elaborate?

_Boly38 Comment_ >> ok 👍  - issue created [#732](https://github.com/geokrety/geokrety-website/issues/732)

btw if I try to submit, I m forwarded back to the first red/errored section 👍 

### ✅ (minor user experience) Type de signalement
After clicking on one move type I expect to go directly to the next step (no next button required here?)


_Kumy Comment_ >> createAnIssuePlease: yes I agree

_Boly38 Comment_ >> ok 👍  - issue created [#733](https://github.com/geokrety/geokrety-website/issues/733)

### ✅ (minor user experience) Donnees supplementaire - captcha not checked
After all green input, I just missed to check "I'm not a robot" and this is what I get as result:
![image](https://user-images.githubusercontent.com/3100576/175018891-047ee3b9-f1ac-484e-b90a-a79a88365e8b.png)

I expect to have last step opened (not first one)


_Kumy Comment_ >> createAnIssuePlease: yes I agree, but that may be a dirty fix in the background :(

_Boly38 Comment_ >> ok 👍  - issue created [#736](https://github.com/geokrety/geokrety-website/issues/736)

## GK geokrety details page

### ✅ comment image - big image limit?
- Does exist a way to set a image width ?
- should the editor set a default width by default ?


I just paste an image url in my move form (/ comment / add image)
And this produce the image with real size by default
(I know that it is not necessarily easy to find a solution to this problem.)

![image](https://user-images.githubusercontent.com/3100576/175019412-10e124e8-5292-4860-b3e7-2e1c437cdf3e.png)


_Kumy Comment_ >> createAnIssuePlease:

_Boly38 Comment_ >> ok 👍  - issue created [#735](https://github.com/geokrety/geokrety-website/issues/735)


### ✅ altitude image - not finished?
If I go to [a given GK details](https://new-theme.staging.geokrety.org/fr/geokrety/GK15171), I can see "altitude image" (if I remember correctly)

![image](https://user-images.githubusercontent.com/3100576/175020715-5c2a9009-aa83-44c2-ac7b-c3589f728cf0.png)

![image](https://user-images.githubusercontent.com/3100576/175020757-7c4a1e88-7db9-4a55-860e-75f4d1ed0893.png)


but that's give me some strange image I couldn't understand:
- either disable the image if there is not enough data to understand it
- or remove this (not mandatory) feature (until finished)

_Kumy Comment_ >> createAnIssuePlease: Agree we should disable it, it's not yet finished, there is some work started on it but it will take me a long time to implement, so let's go for disable it right now #624

_Boly38 Comment_ >> ok 👍  - issue created [#737](https://github.com/geokrety/geokrety-website/issues/737)

## Post-login
### ✅ CGU
Some minor updates/fix:
```
Ce document définit les conditions d’utilisation de « geokrety.org ».

Geokrety.org est un service (ci-après dénommé le « Service »)  de geocaching exploité par des volontaires.

Chaque personne qui crée un compte (ci-après dénommé L’ « Utilisateur ») s’engage à respecter les règles de ces termes et conditions dès la procédure d’enregistrement.

Le service est contrôlé et supervisé par un groupe de bénévoles, ci-après dénommé « l’équipe GK ». 

L'équipe GK n’est pas responsable du contenu posté par les utilisateurs sur le Service, ni des dommages résultant(s?) de l’utilisation des informations du Service.

Vous devez vous assurer que les informations publiées par l’Utilisateur sur le Service ne doivent pas porter atteinte à la législation en vigueur. 

En particulier, les contenus publiés par l’Utilisateur ne doivent pas violer le droit d’auteur de tiers. 

Tous contenus (y compris les descriptions des GeoKrety, illustrations et les entrées dans les journaux) publiés sur le Service le sont sous licence Creative Commons BY-NC-SA version 2.5.

La définition complète de cette licence est disponible en ligne sur https://creativecommons.org/licenses/by-nc-sa/2.5/. 

Le contenu du domaine public est admis. 

L’Utilisateur est directement responsable a(u??)près des ayants droit de toutes les violations dans ce domaine sur les contenus qu'il aura publié.

Nous ne fournissons aucune garantie quant à l’exactitude, rapidité, performance, exhaustivité ou pertinence des informations et des matériaux trouvés ou offerts sur ce site pour tout usage particulier.

Vous reconnaissez que ces informations et matériaux peuvent contenir des inexactitudes ou des erreurs et nous excluons expressément toute responsabilité pour ces inexactitudes ou erreurs dans toute la mesure permise par la Loi.
```

`J'accepte les termes d'utilisation` => `J'accepte les conditions générales d'utilisation` (add `generales` to the secton title too ?)


_Kumy Comment_ >> This is related to translation, I suggest you to directly fix it at https://crowdin.geokrety.org


### ✅ confirmation link 
- not received (but thats maybe because of staging?)

_Kumy Comment_ >> createAnIssuePlease: I have to check the specific mail, some are disabled on staging effectively I didn't expect this one to be disabled

_Boly38 Comment_ >> ok 👍  - issue created [#738](https://github.com/geokrety/geokrety-website/issues/738)

- not translated in french ?
![image](https://user-images.githubusercontent.com/3100576/175024820-2a104213-4e7f-4bf4-98ec-e83c32f206d7.png)

_Kumy Comment_ >> createAnIssuePlease: String is marked to be translatable in the code. And is translated on crowdin. weird...

_Boly38 Comment_ >> ok 👍  - issue created [#739](https://github.com/geokrety/geokrety-website/issues/739)