<p align="justify">

Para compilar o código do Portugol Studio, é necessário o JDK 8 instalado.
O Portugol Studio é uma aplicação Java Swing, desenvolvida utilizando o NetBeans 8.2, que pode ser baixado [aqui](http://netbeans.org).
Como é utilizado o [Swing GUI Builder](https://netbeans.org/features/java/swing.html) para a construção da interface gráfica do Portugol Studio, é recomendável o uso do NetBeans.
</p>

<br>

<p align="justify">

O Portugol Studio utiliza o [Gradle](https://gradle.org) como sistema de automação de build e gerenciamento de dependências.
Por isso, para abrir um projeto Gradle, é preciso instalar o plugin *Gradle Support* no NetBeans. O plugin pode ser instalado pelo menu Ferramentas >> Plugins (Tools >> Plugins) do NetBeans.
</p>

<p align="justify">
Após instalar o plugin e reiniciar o NetBeans, ao usar o menu Arquivo >> Abrir Projeto (File >> Open Project) e selecionar a pasta onde estão os fontes do Portugol Studio, o NetBeans já reconhecerá a pasta como um projeto Gradle.
</p>

<p align="justify">
O Portugol Studio é dividido em sub-projetos. 

![](netbeans-project.png)

Para poder executar o Portugol Studio é preciso compilar todos estes sub-projetos. Assim, com o projeto principal selecionado (como na imagem acima), basta clicar no botão ![build](netbeans-build-button.png) na barra de ferramentas do NetBeans para compilar todos os fontes.
</p>

<p align="justify">
Para executar o Portugol Studio a partir do NetBeans é preciso abrir o sub-projeto `portugol-ide` e executar o arquivo `Lancador.java` no pacote `br.univali.ps.ui`.
</p>

<br>

<div align="right">
   <a href="https://github.com/UNIVALI-LITE/Portugol-Studio/wiki/Fazendo-um-Fork-do-repositório">
      <img src="https://i.imgur.com/cCsIdh6.png" align="right">
   </a>
</div>