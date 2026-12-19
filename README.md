# Identificador de peças e ferragens — cozinha G20170EM

Página que usa a câmera do celular, ao vivo, para identificar qual peça do kit de cozinha G20170EM está na frente dela, pela medida.

## Escala: folha A4 primeiro, depois a câmera pode andar

1. Enquadre uma folha A4 branca (ou um cartão de banco, no modo Peças). Ela é achada como a região clara sem cor; quando o contorno azul estiver certo, toque em **OK, travar a escala**.
2. A partir daí o app segue o piso pela câmera (pontos de canto + fluxo óptico Lucas-Kanade com previsão do movimento + homografia por RANSAC), então a folha pode sair da imagem. Uma grade de 10 cm aparece colada no chão e o selo mostra a distância até a folha.
3. Sempre que a folha inteira volta à imagem, a escala é corrigida por ela ("folha à vista"). Se o rastreio se perde (movimento muito brusco, piso liso sem textura), o app volta ao passo 1.

Num vídeo sintético em que a câmera sai da folha, sobe de 42 para 95 cm e gira, a peça 23 (248 × 616 mm) a 1,1 m da folha foi medida com 0,3 % a 1,6 % de erro.

## Peças

- O contorno da peça é detectado em cada quadro (OpenCV.js) e medido pela escala travada. Contornos cortados pela borda da imagem ou sem contraste com o piso (riscos de tábua) são ignorados.
- **Régua:** mire um canto com a mira, toque em + Ponto, mire o outro. Os pontos ficam presos no chão enquanto o celular se move. Com comprimento e largura medidos, a peça é sugerida.
- A medida é comparada com a lista de peças do manual e a mais provável aparece por cima da imagem.
- "Congelar e ver 3D" mostra as sugestões com um 3D de cada peça e a furação tirada do desenho de peças do manual.

## Ferragens

- Espalhe parafusos, cavilhas e pregos soltos sobre uma folha A4 branca, trave a escala na folha e aproxime o celular o quanto quiser.
- A parte da folha que está na imagem é endireitada (3 px por mm); ferragens cortadas pela borda da imagem não são medidas.
- Cada ferragem é separada do papel e medida: comprimento, largura da cabeça, do corpo, se tem ponta e se é de madeira.
- A medida é comparada com a página "tamanho real" do manual (A, B, C, D, E, G, H, I, J, EE). Porca, pinos, tapa-furos e bucha têm medida estimada e confiança menor.
- "Congelar e conferir" mostra a folha vista de cima com as ferragens numeradas, a medida de cada uma, a quantidade no kit e os passos em que é usada.

Tudo roda no navegador; nenhuma imagem é enviada. Depois da primeira abertura funciona offline.

Bibliotecas incluídas em `vendor/`: OpenCV.js 4.10 (Apache 2.0) e three.js r128 (MIT).
