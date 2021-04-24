---
title: 'Installation and usage of vee-validate'
tags: ["vue"]
draft: true
date: '2021-03-27'
---


Example d'usage de vee-validate dans un component :
L'exemple complet est disponible dans le component AddEditlearner.vue

```html
<ValidationObserver ref="form">
    <form class="text-center" @submit.prevent>
        <ValidationProvider name="email" rules="required|email">
            <input id="email" v-model="learner.email" type="email" name="email" placeholder="E-mail">
        </ValidationProvider>
        <a href="#" class="btn btn-primary" @click.prevent="postLearner(true)">
            Save the learner
        </a>
    </form>
</ValidationObserver>
```  

Comparé à un formulaire classique, il y a quelques balises en plus :
Le ValidationObserver entoure toujours le form, il faut lui donner un attribut ref unique pour le rendre accessible dans les méthodes du composant.  
Le ValidationProvider entoure le champ que l'on veux valider, les règles à verifier sont a fournir via la propriété 'rules'.

C'est aussi simple que ça pour les balises html, l'autre part importante de la validation se passe dans les méthodes du composant.

```javascript
postLearner: async function (edit) {
    this.$refs.form.validateWithInfo().then(async (result) =>  {
        if (result.isValid) {
            // send your valid form 
        } else {
            let errors_decription = ""

            // toutes les erreurs sont ajoutes a la notif ici
            for (const [key, value] of Object.entries(result.errors)) {
                if(value.length) {
                    errors_decription += value[0] + '<br>'
                }
            }

            this.$notify({
                group: 'main-notifications',
                title: 'Erreur dans le formulaire',
                text: 'Des champs ont été incorectement remplis :<br>' + errors_decription,
                type: 'error',
            });
        }
    })
}
```

Lors de l'appel a la methode de soumission du formulaire, on a accès au validationObserver via la ref unique (ici 'form' -> this.$refs.form).
Toute une api est fournie avec l'objet obtenu via this.$refs.form mais dans notre cas on se sert seulement de validateWithInfo(), 
qui nous donne toutes les infos dont on aura besoin (si le form est valide et quelles erreurs sont présentes).

Quelques infos supplementaires importantes :

<ValidationProvider name="email" -> l'attribut name doit être fournis dans le dictionnaire pour qu'il s'affiche avec une forme lisible pour les utilisateurs
(pas 'firstname' mais 'prénom' par exemple).
Le chemin du dictionnaire est resources/js/dictionaries/fr.js

On peut vouloir utiliser des regex, pour ça il faut passer un objet a l'attribut rules du ValidationProvider 
(ex : <ValidationProvider name="phone_number" :rules="{ required: true, regex:/^(?:(?:\+|00)33|0)\s*[1-9](?:[\s.-]*\d{2}){4}$/ }"...>).

Dites-moi s'il vous manque des infos, j'ai poussé mon code sur develop et la liste des formulaires à traiter est disponible sur trello.
