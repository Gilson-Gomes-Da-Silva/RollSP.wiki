## Main.Dart

Iniciando o código da tela inicial, primeiro importamos todas as dependências da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/282927d2-ce47-414f-afcb-e2d27c1570f5)

<br>

Definimos a build da nossa página como stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/2adf3b06-dfdd-424b-bdbf-0b2df3ac6aec)

<br>

Definimos a estrutura básica da página, utilizando o Scaffold, e após isso, utilizamos o "Stack", para que os elementos da página se sobreponham:
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/f52cbf3d-56d8-4f4f-babd-14f284b24a3b)

<br>

Definimos a cor/capa de fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/f3a4ae52-d707-485c-b9b2-27540647ba26)


<br>

Centralizamos um container que encapsula, em um "Row", botões para o Quiz e Acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3dae6717-6d75-442d-a764-6b81eeae5f40)

<br>

Introduzimos um "TextButton" - dentro de um container - para iniciar um roll (levando à página de quiz:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/6f5edfd5-8bac-4b25-8ceb-03eb8c2b6bdd)

<br>

E, por fim, adicionamos o próximo botão de navegação, desta vez direcionando o usuário ao Acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3aae1588-88ec-44f3-a90f-9d585389c2c9)

## Quiz.Dart

Iniciamos a tela de quiz importando as dependências necessárias:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3f574293-dd70-414c-9013-00ca2cb8e7ba)

<br>

Definimos como stateful o método "Quiz":
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/e5f65594-e325-4041-a9f2-a6e50a8698d2)

<br>

São declaradas as variáveis para as perguntas e para as alternativas, declarando a variável do número da questão e a variável da quantidade de acertos:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/def8b210-ff3d-4617-94ed-085965801ff0)

<br>

É declarada uma função que, quando chamada, recarrega a página, mudando de estado e subindo o número da questão atual:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/88c588d4-6b2b-4cac-8991-520883f75029)

<br>

É declarada uma função que atribui o valor das variáveis para o valor correspondente da questão:
Aqui, dependendo da alternativa marcada, a função verificará se a alternativa é uma das corretas, em caso afirmativo, ele soma "+1" ao número de acertos. 
Após isso, é somado o número da questão, para que assim, seja passada para a próxima questão. (frisando que é a função "Recarregar" é chamada antes da troca de questão)
<br>

![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/ecbd9a37-e2e5-4e84-a9c1-69619be62f60)

<br>

Definimos nossa página como stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/890e738d-fda9-4d74-917e-bdc8efa7dd74)

<br>

Definimos a estrutura básica da página - já definindo sua cor de fundo - e utilizamos o "Stack", para que os elementos da página se sobreponham:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/c27ecf16-44ae-487c-82c0-14385c5a1f25)

<br>

Definimos a capa de fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/48522810-d152-4387-a9ac-59d4e1447c5c)

<br>

Aqui, definimos o container principal da página, além de já atribuir um "título" à ele:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/b203b63a-fdb3-42bf-b925-ef2b40e2e368)

<br>

Nestas linhas de código, definimos a caixa de texto da qual o texto introdutório da questão é armazenado com uma função de rolagem vertical:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/5a5351fe-9324-4d47-8673-757e6bc7342a)

<br>

Aqui, definimos o container que armazenará as perguntas:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/cd2c5c07-6468-4feb-b2db-b337988b9b97)

<br>

Aqui, definimos um container que armazenará todas as respostas possíveis da questão:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3b48b7f8-cfb0-45be-a35c-f2ca978cad95)

<br>

E então, as possíveis respostas em si:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/24d524c3-a645-4c31-a40c-ca7e3e7fcba9)
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/330bc140-0df0-4e21-89cc-15dd212afe94)
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/445d6e89-4572-46e8-975f-6c62e664a8b8)

<br>

Por fim, é incrementado um container que encapsula um botão que verifica se há mais questões, em caso positivo, ele passa para a próxima questão, em caso negativo, ele passa para a página de resultado.
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/1086cd1a-be19-4bcc-bc58-f985d38743a2)

