# A lógica do código

O código que descreveremos nesta página é o "Codigo_Sistema.ino", que se encontra na pasta "Codigo_Sistema". Sua função é permitir ao arduino processar corretamente os comandos que serão enviados pela interface gráfica e, consequentemente, fazer com que ele responda corretamente a esses comandos.

O código fundamenta-se em realizar 3 atividades:

1. Receber os dados básicos para o funcionamento do sistema:
    * Modo de operação - por força ou por tempo;
    * Intervalo (de tempo ou de força) no qual os dados devem ser exibidos ao usuário;
    * Fundo de escala.

2. Processar a tensão fornecida pelo conversor analógico-digital e calcular o equivalente em força considerando o fundo de escala.

3. Enviar para a interface gráfica os dados obtidos.

###  **OBS:** Biblioteca <Adafruit_ADS1015.h>

Como explicado no arquivo README.md, o projeto utiliza-se de um conversor analógico-digital (ADS1015) para receber os dados enviados pela prensa ao arduino. Para podermos utilizar os recursos do ADS1015, foi necessário importar a biblioteca "Adafruit ADS1X15 by Adafruit" para a IDE local. Para tanto, basta ir em Sketch>Incluir Biblioteca>Gerenciar Bibliotecas - ou pelo atalho Ctrl+Shift+I - e, em seguida, procurar e instalar a biblioteca em questão.

# Descrição do programa

A seguir, apresentaremos uma descrição das principais funções (rotinas) do programa. Uma maior detalhe da lógica computacional pode ser encontrada nos comentários dentro do próprio código. As funções foram apresentadas aqui na ordem em que se encontram em "Codigo_Sistema.ino".

**_OBS_**: Um detalhe importante é que a fim de termos maior controle sobre o funcionamento do código, decidimos não utilizar a rotina "void loop()" disponível por padrão em arquivos ".ino". No lugar, usamos estruturas básicas de repetição, como "while()", em rotinas específicas, como "void modo_forca()" e "void modo_tempo()".

* ***void setup()***: 
   
Nesta rotina implementamos toda a estrutura geral do código, funcionando como uma "int main()" de um programa padrão da linguagem C. Aqui chamamos as funções "void recebe_dados()" e "void converte_dados()", que recebem as configurações iniciais de funcionamento do programa - modo de operação, intervalo (de tempo ou de força) e fundo de escala - sendo que esses dados são enviadas pela interface gráfica para o arduino. Em seguida, fazemos o programa funcionar no "modo_força()" ou no "modo_tempo()" dependendo do modo operação selecionado pelo usuário.

* ***void recebe_dados()*** e ***void converte_dados()***: 
    
Essas rotinas recebem da interface gráfica o modo de operação, o intervalo (de força ou de tempo) no qual os dados devem ser exibidos ao usuário e o fundo de escala que será usado pelo programa.

* ***void modo_tempo()*** e ***void modo_forca()***: 
    
Essas funções são as responsáveis por manter o programa em um loop de coleta e processamento dos dados advindos da prensa. Esse processo ocorrerá até que o usuário determine o fim do funcionamento do programa - o que é possível por meio da função "receber_parada()".

Dentro das duas funções mencionadas acima temos:

* ***void calculoForca()***:

Essa função recebe diretamente do conversor analógico digital os dados referentes à tensão recebida. A prensa trabalha com uma tensão que varia entre 0 V e 10 V, porém o arduino pode receber, no máximo, 5 V de tensão. Por isso, estabelecemos no circuito um divisor de tensão para que o arduino não fosse danificado. Em decorrência disso, consideramos que a tensão recebida efetivamente varia entre 0 V e 5 V. Considerando que o ADS1115 é de 16 bits, podemos calcular a tensão recebida da seguinte forma:

                                                       5 V ----------- 2^(16)
                                                    tensão ----------- valor_recebido
Assim: tensão = (0,0000762939)x(valor_recebido)

Para sabermos a tensão advinda da prensa, basta multiplicarmos o resultado obtido anteriormente por 2, pois no lugar de 5V teríamos 10 V.

Além desses detalhes, devemos considerar o fundo de escala desejado pelo usuário. Para tanto, utilizamos a função __map_f()__. 