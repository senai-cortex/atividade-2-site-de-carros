# Atividade 2: Site de Carros

Na atividade 2, cada aluno clonou o site do Grêmio feito pelo professor e o transformou em um site próprio. Este é o meu: um site sobre **carros e corridas de endurance**.

**Stack:** HTML · CSS · JavaScript · [model-viewer](https://modelviewer.dev/) (modelos 3D)

## O que tem no site

- **Carros:** Porsche 911 GT3 RS e Porsche 919 Hybrid, com um **modelo 3D** do GT3 RS que dá para girar e dar zoom.
- **Pistas:** Nürburgring Nordschleife e Circuit de la Sarthe (Le Mans), com galeria de fotos.
- **Lightbox:** clicar em um carro ou pista abre a visualização ampliada, com o modelo 3D quando ele existe.
- Layout responsivo com menu de navegação por seções.

## Como rodar

O modelo 3D (`.gltf`) é carregado pelo navegador, e isso não funciona abrindo o `index.html` direto pelo explorador de arquivos. Use um servidor local:

**Com Python:**

```bash
python -m http.server 8080
```

Depois acesse **http://localhost:8080**.

**Com VS Code:** instale a extensão **Live Server**, clique com o botão direito no `index.html` e escolha *Open with Live Server*.

É preciso estar conectado à internet, porque o `model-viewer` é carregado de uma CDN.

## Estrutura

| Arquivo | O que é |
|---|---|
| `index.html` | Página do site |
| `style.css` | Estilos |
| `lightbox.js` | Lightbox e carregamento dos modelos 3D |
| `assets/Cars/` | Imagens e modelo 3D (glTF) dos carros |
| `assets/Pistas/` | Fotos das pistas |

## Créditos

- Base do site: repositório do professor (site do Grêmio), de onde este foi clonado.
- Modelo 3D do Porsche 911 GT3 RS: veja a licença em [`assets/Cars/porsche_gt3_rs/license.txt`](assets/Cars/porsche_gt3_rs/license.txt).
