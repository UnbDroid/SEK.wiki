<br><br>

<img src="https://github.com/UnbDroid/SEK/blob/master/docs/wiki_docs/img/logo2.png" width="800"/>


<br><br>

## Sobre a SEK

O [IEEE Standard Education Kits](http://www.cbrobotica.org/?page_id=64), antiga categoria IEEE LEGO, tem como objetivo apresentar um desafio estimulante para estudantes de graduação que precisam montar robôs autônomos usando kits educacionais aprovados para a competição.

**Chair**: Marcelo Azevedo (marcelo@camaqua.ifsul.edu.br)

## Sobre Como Usar o Repositório

Este repositório é designado para a devida organização de arquivos, tutoriais e informações sobra a categoria IEEE-SEK.

Na direita, na _sidebar_, você encontrará tutorias e dicas de como começar a desenvolver código para os principais módulos que serão usados na competição. Tais tutoriais devem ser usados com o auxílio dos códigos sobre o assunto, encontrados na pasta _src_.

### Modularização do Repositório

Por motivos de organização este repositório é organizado de forma modularizada. Na sua raiz, o repósitorio contem o arquivo README, e os diretórios docs, src, firmware e nxc_setup. No diretório de _docs_, devem conter arquivos apenas relacionados à documentações, arquivos de auxílio e possíveis conteúdos referenciados nessa wiki. A pasta _firmware_ contém as versões mais atualizadas do sistema. O _nxc_setup_ contém arquivos para configurar a linguagem NXC no seu sistema. E finalmente, mas mais importante, as pasta _src_ contém todos os códigos aos quais os tutoriais fazem referência.

Dentro do repositório _src_, existe uma pasta para cada tópico de programação mencionado na _sidebar_. Dentro da pasta dos tópicos, haverão outras duas pastas, a _lib_ e a _include_. A pasta _include_ deverá conter os arquivos de cabeçalho (_headers_), nestes arquivos deverão conter as definições das diretivas de pré-processamento e funções de cada biblioteca, **nestes arquivos que estarão os comentários indicando como utilizar as funções**. A pasta _lib_ conterá as declaração das funções definidas em seu _header_.

```
└── /
    ├── docs
    │   └── wiki_docs
    ├── src
    │   └── tópico
    │       ├── lib
    │       └── include
    ├── firmware
    │   ├── estável
    │   └── instável
    └── nxc_setup
        ├── drivers
        └── linux
```

### Contribuindo Para o Repositório

Por favor ajude na contribuição do repositório. Sinta-se livre para adicionar tutoriais e dicas que você julgar interessantes. No entanto, na contribuição de código, mantenha a modularização e coloque apenas códigos devidamente testados. Tenha certeza que as suas funções estejam devidamente documentadas, principalmente no arquivo _header_. **Caso esteja em dúvida em como realizar a modularização ou os comentários das funções olhe os arquivos já presentes na pasta _src_.**




## Sobre as Equipes Passadas:


### SEK 2016
[SEKKSI](https://github.com/UnbDroid/sekksi2016)|SEKPHI
:----------------------------------------------:|:------------------------------------:
[Abdullah](https://github.com/abdullah-zaiter)  |[Bê](https://github.com/LucasBamidele)
[Luan](https://github.com/luanharaujo)          |[Bruno](https://github.com/bandreghetti)
[Natália](https://github.com/natalia-at)        |Daniel Ervilha
[Schiavini](https://github.com/lschiavini)      |[Sara](https://github.com/orgs/UnbDroid/people/saragc1)
[Minibau](https://github.com/minibauchspiess)   |
Johnny                                          | 

### SEK 2017
[SEK-END](https://github.com/UnbDroid/SEK-END-2017)|[SEK-SABB](https://github.com/UnbDroid/SEK-Sabb-2017)|SEK-BIBI
:-------------------------------------------------:|:---------------------------------------------------:|:------:
[Adir](https://github.com/CarlosAdir)             |[Lucas](https://github.com/lucasaafaria)             |[Backhaus](https://github.com/NataliaBackhaus)
[Kayna](https://github.com/UmBeloGramadoVerde)    |[Matheus](https://github.com/MathCastro)             |[Bibi](https://github.com/glins97)
[Rodrigo](https://github.com/DigoZM)              |[Metal](https://github.com/rafael-at97)              |[Takashi](https://github.com/Takashi-san)
[Vieira](https://github.com/vieira-gabriel)       |[Rebeca](https://github.com/rebecahss)               |[Vanessa](https://github.com/vanessarg)

### SEK 2018
[SEKREDITA](https://github.com/UnbDroid/SEKREDITA) | [SEKMANDA](https://github.com/UnbDroid/SEKMANDA-2018)
:-------------------------------------------------:|:---------------------------------------------------:
[Bitt](https://github.com/MatBitt)                |[Bianca](https://github.com/BiancaBoueri)
[Isabella](https://github.com/isabellavidal)      |[Gonçalves](https://github.com/gabrielgcp)
[Rosana](https://github.com/rosantori)            |[Renato](https://github.com/Skalwalker) 
[Saman](https://github.com/PedroSaman)            |[Valesca](https://github.com/valsoares)