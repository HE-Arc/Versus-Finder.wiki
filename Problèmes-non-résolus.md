# Issues

* Incohérence du contexte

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