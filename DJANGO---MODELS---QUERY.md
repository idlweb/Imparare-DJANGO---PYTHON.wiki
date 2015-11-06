In attesa di trovare un'alternativa in ORM l'unico modo che ho trovato di ricercare alternativamente in 'cognome + nome' e in 'nome + cognome' è facendo così:

You'll have to use some SQL for this. Either raw:

`**xyz.objects.raw("SELECT * FROM xyz WHERE col3 != CONCAT(col1, col2)")**`

or extra:

`**xyz.objects.extra(where=["col3 != CONCAT(col1, col2)"])**`

Qui invece abbiamo un esempio di integrazione con l'opzione di CHOICE nel models:

`**persons =  GetPersons().extra(select={'full_name': "concatenate( first, last) "} )**`
`**choices = persons.values_list('id', 'full_name')**`
and ...

the second one use list comprehension:

`**choices = [ ( p.id, '{0} {1}'.format( p.first, p.last ),) for p in GetPersons() ]**`

Questo mi sa che non funziona:

`**qs = Report.objects.filter(job=self, persona__identity="u" + F("user__id"))**`

e questo?

`**Report.objects.extra({**`
  `**where=['(`persona`.`identity` = CONCAT("u", `report`.`user_id`)']**`
`**})**`

Un alias può sempre servire!

`**Foo.objects.filter(cond=1).extra(select={'sth_shiny':'my_field'})**`
