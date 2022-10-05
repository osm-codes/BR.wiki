
A Grade Científica oferece recursos amplos, 40 níveis com geocódigos em notação hexadecimal (*base16h*), para aplicações científicas e administrativas, substituindo, com inúmeras vantagens, a Grade Estatísica do IBGE. A rigor ela é um **conjunto de grades**, cada uma delas oferecendo um tamanho de célula diferente, e todas elas organizadas de forma hierárquica, conforme o diagrama abaixo. <!-- https://osm.codes/BR+D  [base16h](osm.codes/_foundations/art1.pdf)  -->

![image](https://user-images.githubusercontent.com/1651447/193805789-b538783b-724d-4b7f-8d5a-c38ef7bd8cec.png)

Nota. Grade Postal é um subconjunto da Grade Científica, faz uso da notação *base32*, mais compacta porém com apenas 9 níveis, e seu uso se restringe aos municípios.

<!-- img align="right" src="https://user-images.githubusercontent.com/1651447/193799196-d285eb2b-76bf-4315-abf6-6f6b5faf3c68.png"/ -->

## Grade L0 de cobertura

A tabela abaixo mostra como garantir a compatibilidade com as potências de dois: foi essa a escolha adotada. Também optou-se por uma cobertura que consumisse apenas um digito hexadecimal, ou seja, com no máximo 16 células de cobertura.

![image](https://user-images.githubusercontent.com/1651447/193955907-6a5928a2-80a6-411f-9257-21728b4061ca.png)

### Porque não a cobertura IBGE?

A Grade IBGE foi concebida para satisfazer os antigos padrões grades e escalas baseadas nos múltiplos de 5.  Para adaptar para as potências de dois seria necessário ajustar por exemplo à grade de células com 1 km de lado. Disso resultaria uma grade de cobertua com células de 512 km de lado, conforme ilustrado abaixo. O quadrante 82 por exemplo ainda receberia o mesmo rótulo e ocuparia praticamente a mesma área que o ID_82 original. 
  
<img align="right" src="https://user-images.githubusercontent.com/1651447/193807722-da949315-5a75-4687-a517-6e7fac760af6.png"/>


![image](https://user-images.githubusercontent.com/1651447/193807253-188d95f4-dccf-4f33-b169-a71d7a032d29.png)

Todavia, como a referência foi o 1km, quando subdividimos 1km em potências de 2 já não obtemos números inteiros, até chegar ao metro. Desse modo perderíamos a compatibilidade com as potências de 2 nas escalas de metros e centenas de metros. Resultaria em uma compatibilidade apenas "marginal" com o padrão IBGE e apenas marginal com o padrão das potências de dois. 


...

...

----

## Evitando confusão com os geocódigos

Brasília é o Distrito Federeal, abreviado como DF, ou seja, [BR-DF](https://osm.codes/BR-DF). 
O geocódigo científico [BR+DF](http://osm.codes/BR+DF) representa uma célula de ~68700 km² que cobre Campinas e São Paulo.
O gecódigo postal absoluto  [BR~DF](http://osm.codes/BR~DF) a rigor não existe, mas pode ter um resultado inesperado.

-----

Lembretes: [antigo ppt com rascunhos](https://addressforall-my.sharepoint.com/:p:/g/personal/thierry_addressforall_org/EQ91jK5GgpRIto2eRa269-8BI7DoiyxHvMrinTgteTBKrw?rtime=u0JOkKKl2kg).


