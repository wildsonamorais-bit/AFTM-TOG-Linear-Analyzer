# AFTM – TOG Linear Analyzer

Aplicativo web 100% client-side para análise de imagens AFTM, extração RGB por ROI, regressão linear OLS e previsão de TOG.

## Como usar
1. Abra `index.html` no navegador.
2. Importe imagens de calibração.
3. Revise a concentração identificada no nome do arquivo.
4. Defina a ROI e clique em **Aplicar ROI a todas e analisar**.
5. Escolha a variável analítica.
6. Avalie a curva, estatísticas, ANOVA e diagnósticos.
7. Salve o modelo JSON.
8. Importe uma nova imagem em **Prever TOG**.

## Padrões de nome reconhecidos
Exemplos: `Amostra_10ppm.jpg`, `TOG_20_ppm.png`, `M4_28ppm.jpg`, `TOG-42.5ppm.png`.

## GitHub Pages
- Crie um novo repositório no GitHub.
- Envie `index.html` e este `README.md`.
- Acesse **Settings → Pages → Deploy from a branch → main → /(root) → Save**.

## Observações científicas
- A regressão é univariada OLS: `Y = TOG (ppm)` e `X = resposta da imagem`.
- Amostras de validação não participam do ajuste.
- Amostras desconhecidas são previstas apenas pelo modelo.
- O app alerta quando a resposta está fora da faixa de calibração.
- R² alto, isoladamente, não comprova validade analítica.

## Privacidade
As imagens são processadas localmente no navegador. Não há upload automático para servidores externos.
