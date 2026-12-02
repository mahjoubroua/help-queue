Q1: non pas les meme nom de tickets  car en utilise le "fake()" ce sont des fake data
Q2: la reponse obtenus par /tickets/999 c'est eurreur [404Not Found] et voila partie du code a
cherché le ticket [public function show(Ticket $ticket)]
Q3: une erreur 404 (ticket introuvable), car il cherche un ticket ayant l'identifiant create
Q4:Après avoir supprimé temporairement la ligne @csrf du formulaire et envoyé les données, Laravel affiche une erreur :
Erreur 419 – Page Expired ,@csrf est indispensable dans les formulaires Laravel utilisant les méthodes POST, PUT, PATCH ou DELETE. Elle permet de renforcer la sécurité de l'application contre les attaques CSRF.
Q5: 1/ The name field is required.,The topic field is required.
2/ The topic field is required.
3/Laravel utilise la fonction old() pour conserver les données déjà saisies et éviter à l'utilisateur de remplir à nouveau les champs.
Q6: il vérifie la  valeur côté serveur et la refuse parce qu'elle ne fait pas partie des valeurs autorisées dans Ticket::TOPICS
Q7: <input type="hidden" name="_token" value="..."> Le champ _token assure la sécurité contre les attaques CSRF, tandis que le champ _method permet de supprimer un ticket en utilisant la méthode HTTP DELETE.
7.1/
  GET|HEAD   tickets .......................................................... tickets.index › TicketController@index
  POST       tickets .......................................................... tickets.store › TicketController@store
  GET|HEAD   tickets/create ................................................. tickets.create › TicketController@create
  GET|HEAD   tickets/{ticket} ................................................... tickets.show › TicketController@show
  DELETE     tickets/{ticket} ............................................. tickets.destroy › TicketController@destroy

                                                                                                    Showing [5] routes
Q8: 
  GET|HEAD   tickets .......................................................... tickets.index › TicketController@index
  POST       tickets .......................................................... tickets.store › TicketController@store
  GET|HEAD   tickets/create ................................................. tickets.create › TicketController@create
  GET|HEAD   tickets/{ticket} ................................................... tickets.show › TicketController@show
  DELETE     tickets/{ticket} ............................................. tickets.destroy › TicketController@destroy

                                                                                                    Showing [5] routes
Le code des routes est devenu plus court et plus simple. Route::resource() permet de créer automatiquement les routes CRUD d'une application. Il simplifie le code, évite les répétitions et facilite la maintenance du projet.
Questions de fin de TP:
1-Parce que Laravel examine les routes de haut en bas.
2-Sans @csrf, Laravel affiche généralement une erreur :419 – Page Expired
Le jeton CSRF permet de vérifier que la requête provient d'un formulaire légitime.
3-Parce que les utilisateurs peuvent modifier les données du formulaire avec les outils de développement du navigateur.
