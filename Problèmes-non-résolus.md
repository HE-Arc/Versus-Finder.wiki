# Issues

* Incohérence du contexte
* Plusieurs jeux

## Incohérence du contexte
* **Problème** : lorsqu'un utilisateur veut accéder à une page informative d'un autre utilisateur via l'uri, le contenu de la page est incohérent. Les informations affichées seront toujours celles de l'utilisateur connecté.
* **Cause éventuelle** : La page étant base.html qui elle aussi possède son contexte. Il est possible que celui créé par la fonction ci-dessous soit écrasé par celui de base.
* **Contournement** : Création de variables spéciales pour le contexte de chaque page devant afficher des données d'un utilisateur depuis l'uri.
```python
def gameprofile_show(request, gameprofile_id):
    ''' Display the gameprofile according to given user and gameprofile ids'''
    gameprofile_from_uri = UserGameProfile.objects.get(id=gameprofile_id)

    # Check is user is authenticate
    if request.user.is_authenticated:
        context = {}
        context['user'] = request.user
        context['gameprofile'] = request.user.get_user_profile()
        context['game'] = gameprofile_from_uri.game
        context['characters'] = Character.objects.all().order_by('name')

        # Workaround (https://github.com/HE-Arc/Versus-Finder/wiki/Probl%C3%A8mes-non-r%C3%A9solus)
        context['content_gameprofile'] = gameprofile_from_uri

        return render(request, 'versusfinder_app/gameprofile/show.html', context)
```

## Plusieurs jeux
* Avec la structure de données actuelle, il est très complexe de mettre en place une gestion de plusieurs jeux. Des mauvais choix de conception on été commis en amont.
* Afin de corriger cela il faudra déjà dans un premier temps modifier la fonction ```get_user_profile()``` tel que
```python
def get_user_profile(self, game_id):
    game = Game.objects.get(id=game_id)
    return UserGameProfile.objects.filter(user=self).filter(game=game)
auth.models.User.add_to_class('get_user_profile', get_user_profile)
```
* Cela étant fait il serait nécessaire par la suite de déplacer, matchs et disponibilités dans le modèle user et non pas gameprofile. 
* Cette modification permetterait également d'alléger les vérifications autour du gameprofile dans les vues pour home et dashboard.