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

altre possibilità più pytoniche:

`class PersonObjects(Manager):`
    `attrs = { `
        `'fullName': "CONCAT(firstName, ' ', name)"`
    `}   `
    `def get_query_set(self):`
        `return super(PersonObjects, self).get_query_set().extra(`
            `select=self.attrs)`

I also configured this in my model:

`objects = managers.PersonObjects()`

It's not a bug. filter() only inspects model definitions, so it doesn't recognize fullName as a declared field (because it's not - it's an extra argument in a query).

You can add the fullName to WHERE using extra():

`Person.objects.extra(where=["fullName LIKE %s"], params=["Alexei%"])`

o diretto (meno elegante)

`models.Person.objects.extra(where=["CONCAT(firstName, ' ', name) LIKE %s"], params=['Alexei%'])`

con Python:

`from django.db.models import Aggregate`
`from django.db.models.sql.aggregates import Aggregate as SQLAggregate`

`class SqlAggregate(SQLAggregate):`
    `sql_function = 'CONCAT_WS'`
    `sql_template = u'%(function)s(" ", %(field)s, %(columns_to_concatenate)s)'`

    `def as_sql(self, qn, connection):`
        `self.extra['columns_to_concatenate'] = ', '.join(`
        `['.'.join([qn(self.col[0]), qn(c.strip())]) for c in self.extra['with_columns'].split(',')])`
        `return super(SqlAggregate, self).as_sql(qn, connection)`

`class Concatenate(Aggregate):`
    `sql = SqlAggregate`

    `def __init__(self, expression, **extra):`
        `super(Concatenate, self).__init__(`
            `expression,`
            `**extra)`

    `def add_to_query(self, query, alias, col, source, is_summary):`

        `aggregate = self.sql(col,`
                         `source=source,`
                         `is_summary=is_summary,`
                         `**self.extra)`

        `query.aggregates[alias] = aggregate`