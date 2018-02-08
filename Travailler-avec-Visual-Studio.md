* Pendant l'exécution de l'application, il n'est pas possible de modifier le code C# (contrôleur). Par contre on peut modifier la vue (.cshtml). Celle-ci sera recompilée dès qu'on y accèdera.

* Problème "Access denied": Il arrive que le build de la solution échoue en raison d'un access denied sur des fichiers (' ...bin/roslyn...'). Pour se sortir de cet état, il faut tuer le processus "VBCSCompiler" à partir du task manager :-(
