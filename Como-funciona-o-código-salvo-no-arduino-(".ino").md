# Esboço do código

O código que descreveremos nesta página é o "Codigo_Sistema.ino", que se encontra na pasta "Codigo_Sistema". Sua função é permitir ao arduino processar corretamente os comandos que serão enviados pela interface gráfica e, consequentemente, fazer com que ele responda corretamente a esses comandos.

O código fundamenta-se em realizar 3 atividades:

1. Receber os dados básicos para o funcionamento do sistema:
    * Modo de operação - por força ou por tempo;
    * Intervalo (de tempo ou de força) no qual os dados devem ser exibidos ao usuário;
    * Fundo de escala.

2. Processar a tensão fornecida pelo conversor analógico-digital e calcular o equivalente em força dentro das margens do fundo de escala.

3. Enviar para a interface gráfica os dados obtidos.
 
# Biblioteca <Adafruit_ADS1015.h>

Como explicado no arquivo README.md, o projeto utiliza-se de um conversor analógico-digital (ADS1015) para receber os dados enviados pela prensa ao arduino. Para podermos utilizar os recursos do ADS1015, foi necessário importar a biblioteca "Adafruit ADS1X15 by Adafruit" para a IDE local. Para tanto, basta ir em Sketch>Incluir Biblioteca>Gerenciar Bibliotecas - ou pelo atalho Ctrl+Shift+I - e, em seguida, procurar e instalar a biblioteca em questão.



