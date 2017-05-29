## Biblioteca JENA
Artigo sobre ontologias e a Jena Library.

Introdução:
Neste artigo introduziremos o conceito de Ontologia e o uso da biblioteca Jena que vai emitir como artefato um protótipo visual das classes de um determinado arquivo de ontologia (.owl) .

Introdução a Ontologia:
Ontologia é tudo aquilo que deseja ser explicado por meio de catalogação (podemos citar autores de renome nesta parte).

Introdução a Biblioteca Jena:
A biblioteca Jena é bastante conhecida no ramo da Ontologia por meio da computação (Java).
Ela permite fazer um CRUD (Create, Read, Update, Delete) em arquivos .owl  Por meio das OntClass(classes Ontologias) entre outras operações.

Objetivos do protótipo:
Listar as classes com as subclasses de maneira recursiva (subclasses dentro de subclasses), sobre uma página web.

Limitações atuais:
Para a visualização dinâmica das classes atualmente estamos usando a tag <Summary> que é implementada nos seguintes navegadores:Chrome(na versão 12.0), Mozila Firefox(na versão 48.0), Safari(na versão 6.0) e Opera(na versão 15.0), ou seja não a suporte ao Internet Explorer e a Edge(que são navegadores conhecidos).


Explicação técnica do código do protótipo:

Classe Ontologia:
Método construtor: ele recebe dois argumentos o primeiro é o caminho e o segundo é a URI que é a chave para a leitura das classes do arquivo.

Método listarClasses: ele não possui a argumentos, e ele retorna uma lista de String na qual será escrito o código. 
Este método suporta os seguintes partes nas quais vamos destacar:

OntModel inf = ModelFactory.createOntologyModel(OntModelSpec.OWL_MEM);
OntModel é uma Interface, ou seja, ela só pode se iniciada via chamada de método no caso createOntologyModel, que recebe com argumento o tipo de ontologia que no nosso caso será OWL_MEM.

InputStream in = FileManager.get().open(inputFileName);
Esta parte é o gerenciador de arquivos que recebe como parâmetro o caminho de um determinado arquivo, no nosso caso os arquivos de extensão .owl .

ExtendedIterator classes = inf.listClasses();
ExtendedIterator  esta classe interage entre as classes da ontologia.

String VSubClasses = c.getLocalName();
Converte modelo Classe em uma String para fins de visualização e manipulação.

OntClass essaClasse = (OntClass) classes.next();
Busca a próxima classe. 

if (essaClasse.hasSubClass()) 
Verifica se a classe possui subclasses, se sim aciona os métodos de listagem e recursividade, se 
não apenas exibe o nome da classe.

OntClass cla = inf.getOntClass(URI + vClasse);
Transforma “cla” em uma classe ontológica que preciso da URI que é a chave para achar as classes(como dito anteriormente) concaternado com o nome da classe, para fazer uma “chave de busca”.

for (Iterator i = cla.listSubClasses(); i.hasNext();) 
Percorre todas as subclasses de uma determinada classe.

Conclusão:
O protótipo poderá ser modificado para os casos de estudos posteriores, porém o seu atual estado ele pode auxiliar visualmente a árvore de classes, mesmo que de uma maneira simples, além do mais a estrutura do projeto pode ser modificada porque na atual implementação ela gera uma lista de String que contém o código HTML, talvez não seja a melhor forma de fazê-lo.
