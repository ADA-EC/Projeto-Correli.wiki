# A lógica do código

O código que descreveremos nesta página é o "Codigo_Sistema.ino", que se encontra na pasta "Codigo_Sistema". Sua função é permitir ao arduino processar corretamente os comandos que serão enviados pela interface gráfica e, consequentemente, fazer com que ele responda corretamente a esses comandos.

O código fundamenta-se em realizar 3 atividades:

1. Receber os dados básicos para o funcionamento do sistema:
    * Modo de operação - por força ou por tempo;
    * Intervalo (de tempo ou de força) no qual os dados devem ser exibidos ao usuário;
    * Fundo de escala.

2. Processar a tensão fornecida pelo conversor analógico-digital e calcular o equivalente em força considerando o fundo de escala.

3. Enviar para a interface gráfica os dados obtidos.

# Descrição do programa

A seguir, apresentaremos uma descrição das principais funções (rotinas) do programa. Uma maior detalhe da lógica computacional pode ser encontrada nos comentários dentro do próprio código. As funções foram apresentadas aqui na ordem em que se encontram em "Codigo_Sistema.ino".

**_OBS_**: Um detalhe importante é que a fim de termos maior controle sobre o funcionamento do código, decidimos não utilizar a rotina "void loop()" disponível por padrão em arquivos ".ino". No lugar, usamos estruturas básicas de repetição, como "while()", em rotinas específicas, como "void modo_forca()" e "void modo_tempo()".

* ***void setup()***: 
   
Nesta rotina implementamos toda a estrutura geral do código, funcionando como uma "int main()" de um programa padrão da linguagem C. Aqui chamamos as funções "void recebe_dados()" e "void converte_dados()", que recebem as configurações iniciais de funcionamento do programa - modo de operação, intervalo (de tempo ou de força) e fundo de escala - sendo que esses dados são enviadas pela interface gráfica para o arduino. Em seguida, fazemos o programa funcionar no "modo_força()" ou no "modo_tempo()" dependendo do modo operação selecionado pelo usuário.

* ***void recebe_dados()*** e ***void converte_dados()***: 
    
Essas rotinas recebem da interface gráfica o modo de operação, o intervalo (de força ou de tempo) no qual os dados devem ser exibidos ao usuário e o fundo de escala que será usado pelo programa.

* ***void modo_tempo()*** e ***void modo_forca()***: 
    
Essas funções são as responsáveis por manter o programa em um loop de coleta e processamento dos dados advindos da prensa. Esse processo ocorrerá até que o usuário determine o fim do funcionamento do programa - o que é possível por meio da função "receber_parada()".
 
# Biblioteca <Adafruit_ADS1015.h>

Como explicado no arquivo README.md, o projeto utiliza-se de um conversor analógico-digital (ADS1015) para receber os dados enviados pela prensa ao arduino. Para podermos utilizar os recursos do ADS1015, foi necessário importar a biblioteca "Adafruit ADS1X15 by Adafruit" para a IDE local. Para tanto, basta ir em Sketch>Incluir Biblioteca>Gerenciar Bibliotecas - ou pelo atalho Ctrl+Shift+I - e, em seguida, procurar e instalar a biblioteca em questão.



