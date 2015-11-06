L'utilizzo raw dell'sql in Django, a volte, sembra ancora necessario!

Come faccio a fare una where 'raw'  utilizando una variabile che deve essere contenuta in un campo?

Ipotesi n. 1:
`**mysql_query("**`
`**SELECT ***`
`**FROM `table`**`
`**WHERE `column` LIKE '%{$needle}%'**`
`**");**`

Ipotesi n. 2:
`**SELECT ***`
  `**FROM `table`**`
 `**WHERE INSTR(`column`, '{$needle}') > 0**`

Ipotesi n. 3:
`**mysql_query("**`
`**SELECT * FROM `table`**`
`**WHERE LOCATE('{$needle}','column') > 0**`
`**");**`

