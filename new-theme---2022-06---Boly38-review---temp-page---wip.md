Following [new theme migration #618](https://github.com/geokrety/geokrety-website/issues/618), here is @boly38 notes
## GK home page

### (minor style) tracking code
`Veuillez entrer son Tracking Code ici :` > `Saisir le Tracking Code ici :` in order to avoid cariage return ?
![image](https://user-images.githubusercontent.com/3100576/175016683-c3386afa-229d-4066-962d-6e7ed439f48e.png)


## GK (new) move page

### (minor data) - Tracking code helper

![image](https://user-images.githubusercontent.com/3100576/175015910-2f6bd576-3b91-47fe-8949-3363d80d2b1f.png)
- helper popin example is a real geokrety tracking code : is that wanted?

### (minor user experience) Move a geokrety - where is submit buttons?

Submit button is by default hidden in last section "Données supplémentaires": not visible for a non initied used
![image](https://user-images.githubusercontent.com/3100576/175016435-badb417a-94c8-4d8d-90a2-447907982127.png)

I would say it would be great to 
- either open this section in default view
- or move submit button out of section at the bottom

but user may have to follow "next button": ok 

that's give me in trouble to follow the steps: maybe set a step number / total in section title to represent the fact that we are in progress and have to enter more information to submit ?
- 1/4 - Objet voyageur (GeoKret)
- 2/4 Type de signalement
...

### (minor user experience) invalid tracking code
After setting an invalid tracking code, the "next" button is enable and move me to the next step: is that wanted?

 expect to get an error or a disable button.

btw if I try to submit, I m forwarded back to the first red/errored section 👍 

### (minor user experience) Type de signalement
After clicking on one move type I expect to go directly to the next step (no next button required here?)

### (minor user experience) Donnees supplementaire - captcha not checked
After all green input, I just missed to check "I'm not a robot" and this is what I get as result:
![image](https://user-images.githubusercontent.com/3100576/175018891-047ee3b9-f1ac-484e-b90a-a79a88365e8b.png)

I expect to have last step opened (not first one)


## GK geokrety details page

### comment image - big image limit?
- Does exist a way to set a image width ?
- should the editor set a default width by default ?


I just paste an image url in my move form (/ comment / add image)
And this produce the image with real size by default
(I know that it is not necessarily easy to find a solution to this problem.)

![image](https://user-images.githubusercontent.com/3100576/175019412-10e124e8-5292-4860-b3e7-2e1c437cdf3e.png)

### altitude image - not finished?
If I go to [a given GK details](https://new-theme.staging.geokrety.org/fr/geokrety/GK15171), I can see "altitude image" (if I remember correctly)

![image](https://user-images.githubusercontent.com/3100576/175020715-5c2a9009-aa83-44c2-ac7b-c3589f728cf0.png)

![image](https://user-images.githubusercontent.com/3100576/175020757-7c4a1e88-7db9-4a55-860e-75f4d1ed0893.png)


but that's give me some strange image I couldn't understand:
- either disable the image if there is not enough data to understand it
- or remove this (not mandatory) feature (until finished)