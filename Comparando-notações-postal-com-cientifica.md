Comparando tamanhos de célula e sua representação através de OSMcodes postal ou científico. 

<img align="right" src="https://user-images.githubusercontent.com/1651447/203955580-fc6727c0-8f09-4a89-9d9a-3a7af6564058.png"/>

Exemplo da célula [BR-SP-Campinas~HBMD](https://osm.codes/BR-SP-Campinas~HBMD) (32 metros de lado), em sua representação **postal**, que oferece apenas mais duas opções de células menores, exemplificadas por:  [HBMF0](https://osm.codes/BR-SP-Campinas~HBMF0) e [HBMF20](https://osm.codes/BR-SP-Campinas~HBMF20).

Correspondem respectivamente aos níveis hierárquicos <br/> *L*15 (32 m de lado), *L*17½ (\~5,6 m) e *L*20 (1 m). 

Entre os níveis *L*15 e *L*20 teríamos  *L*15½, *L*16, etc. mas a base32 do OSMcode postal não consegue representa-los. Apenas a base16h, menos compacta e utilizada no OSMcode de notação científica, tem a capacidade de representar todos os níveis.


Exemplo da **mesma célula**, agora em sua representação **científica** [BR+DFB5AA9BJ](https://osm.codes/BR+DFB5AA9BJ), permitndo o uso ma graduação muito maior antes de chegar no metro:  DFB5AA9BQ, DFB5AA9BQ, DFB5AA9E0, DFB5AA9E1G, DFB5AA9E4J, DFB5AA9E4Q, DFB5AA9E50, ...

![image](https://user-images.githubusercontent.com/1651447/203974692-37ed5bbb-2024-4dba-b802-a2f256802cce.png)

Com o OSMcode científico, além do número muito maior de níveis, cada célula pode ser subdividia por qualquer tamanho, por exemplo sub-grades com 16 células-filhas:

![image](https://user-images.githubusercontent.com/1651447/203978968-f42c534d-eaf4-46a6-9a31-d60d13178d29.png)

