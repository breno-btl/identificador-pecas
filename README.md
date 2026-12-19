# Identificador de peças — cozinha G20170EM

Página que usa a câmera do celular, ao vivo, para identificar qual peça do kit de cozinha G20170EM está na frente dela, pela medida.

- Deite a peça num piso liso, ponha uma folha A4 encostada nela e enquadre as duas de cima.
- O contorno da peça e o da folha são detectados em cada quadro (OpenCV.js); a folha dá a escala e corrige a perspectiva.
- A medida é comparada com a lista de peças do manual e a mais provável aparece por cima da imagem.
- "Congelar e ver 3D" mostra as sugestões com um 3D de cada peça e a furação tirada do desenho de peças do manual.

Tudo roda no navegador; nenhuma imagem é enviada. Depois da primeira abertura funciona offline.

Bibliotecas incluídas em `vendor/`: OpenCV.js 4.10 (Apache 2.0) e three.js r128 (MIT).
