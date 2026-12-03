VIDEO EDITOR
============

Editor de vídeo simples e rápido para Windows 10 e 11. Você importa um vídeo, corta e divide em partes, muda a velocidade, aplica filtros e efeitos, coloca textos, imagens e música, e exporta o resultado. (Dentro do programa, o nome que aparece no topo é "Violeta".)

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Importar vídeo
   - Botão "Importar" no topo, ou arraste o arquivo de vídeo para dentro da janela.
   - O programa também aceita arrastar imagens e áudios para a janela: eles entram como imagem sobre o vídeo e como música.
   - Ao abrir, ele já mostra um projeto de exemplo com três cenas de 4 segundos, para você testar as ferramentas.
   - Importar um novo vídeo substitui o projeto atual.

2) Reprodução e linha do tempo
   - Botão de reproduzir e pausar, com o tempo atual e o tempo total ao lado.
   - Linha do tempo com régua de segundos, faixa de vídeo e faixa de textos.
   - Clique na linha do tempo para ir até aquele ponto, ou arraste para passar pelo vídeo.
   - Zoom da linha do tempo pelos botões + e -, por Ctrl + roda do mouse ou com dois dedos (em telas de toque).

3) Dividir e excluir
   - Dividir: corta o clipe no ponto onde o cursor está, criando dois clipes.
   - Excluir: remove o clipe selecionado (o programa sempre mantém pelo menos um clipe).

4) Velocidade
   - Botão que alterna a velocidade do clipe: 0,5x (câmera lenta), 1x (normal) ou 2x (rápido).

5) Filtros
   - Quatro filtros, que alternam a cada clique: Original, Noir (preto e branco), Violeta e Vívido.

6) Saturação
   - Controle deslizante de 0% a 200% para a cor de cada clipe.

7) Efeitos CGI
   - Cinco opções por clipe: Nenhum, Partículas, Glitch, VHS e Neon.

8) Texto
   - Botão "Texto" (ou tecla T): digite até 40 caracteres e clique em "Adicionar texto" (ou Enter).
   - O texto aparece no vídeo a partir do ponto atual, por 3 segundos, e fica visível também na faixa de textos da linha do tempo.

9) Imagem sobre o vídeo
   - Botão "Imagem": adiciona uma imagem por cima do vídeo.
   - Arraste a imagem para mudar a posição.
   - Toque ou clique nela para abrir o controle de tamanho (de 5% a 100%) e o botão para remover.

10) Áudio e música
   - Botão "Áudio": controla o volume do clipe (0% a 100%) e permite silenciar.
   - Botão "Música MP3": adiciona uma música de fundo, com controle de volume e opção de remover.

11) Proporção da tela
   - Alterna entre 9:16 (vertical), 16:9 (horizontal), 1:1 (quadrado) e 4:5.

12) Exportar
   - Botão "Exportar": grava o vídeo final com filtros, efeitos, textos, imagens e áudio, na proporção escolhida.
   - Mostra a porcentagem de progresso durante a exportação.
   - O arquivo sai em WebM (ou MP4, quando o computador suporta).
   - Ao terminar, aparece uma janela com a prévia e o botão "Baixar arquivo".

13) Atalhos de teclado
   - Espaço: reproduzir ou pausar
   - S: dividir o clipe
   - Delete: excluir o clipe
   - T: adicionar texto
   - Setas esquerda e direita: voltar ou avançar 0,1 segundo (com Shift, 1 segundo)
   - Home e End: ir para o início ou para o fim
   - + e -: zoom da linha do tempo
   - Ctrl + roda do mouse: zoom da linha do tempo


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do editor vem embutido no próprio programa.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, confortável para os olhos.


OBSERVAÇÕES IMPORTANTES
-----------------------

- O projeto não é salvo. Se você fechar o programa, a edição é perdida. Exporte o vídeo antes de fechar.
- A exportação é feita em tempo real: ela demora o mesmo tempo que o vídeo dura.
- Durante a exportação, as ferramentas ficam bloqueadas até terminar.
- As imagens adicionadas ficam visíveis durante todo o vídeo.
- A fonte Sora, usada na interface, é carregada da internet. Sem conexão, o programa usa uma fonte padrão no lugar.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro, com Canvas e MediaRecorder para gravar o vídeo final
