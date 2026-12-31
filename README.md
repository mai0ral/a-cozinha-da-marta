# A Cozinha da Marta

Refeições preparadas com antecedência: monta na marmita, leva ao forno, guarda no frigorífico. A app tem receitas de pequeno-almoço e de refeições (almoço ou jantar), um plano semanal, o stock de marmitas já feitas e uma lista de compras feita a partir do plano.

É uma única página HTML (`index.html`), sem base de dados. Dentro do script da página:

- `R` são as receitas. Os ingredientes escrevem-se como `200g aveia;2 banana|esmagadas`: quantidade, unidade, artigo e, depois da barra, uma nota.
- `ITEMS` são os artigos, com o corredor do supermercado e o nome no singular e no plural. Cada artigo deve usar sempre a mesma unidade, para a lista de compras somar bem.
- `B` são os separadores.

Plano da semana, stock, compras, receitas apagadas e receitas movidas ficam guardados no navegador de cada dispositivo.
