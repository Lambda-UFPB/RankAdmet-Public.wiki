## Visão Geral

RankAdmet é uma ferramenta de linha de comando voltada para a triagem de moléculas em projetos de descoberta de fármacos. Ela gera um planilha que classifica moléculas a partir de seu perfil ADMET, apresentando resultados ranqueados e destacados por cores (verde, amarelo e vermelho) para facilitar a interpretação. 

O programa evoluiu ao longo do tempo que estava em testes, de sua versão inicial até a versão 0.2.2, o programa dependia do AdmetLab 3.0, por isso o Rankadmet disponibilizava uma ferramenta de divisão de arquivos SDF em lotes de 299 moléculas, para se adequar a exigência de arquivo de entrada do Admetlab, além de permitir o ajuste de pesos para os cálculos dos grupos e de um score geral. Nas versões mais recente, a partir da 0.3.0, o processamento é feito diretamente a partir de arquivos SDF de qualquer tamanho ou de arquivos .smi, com predições fornecidas pela biblioteca Admet-AI, o ranqueamento é baseado em scores de predição de toxicidade criados pelo próprio programa, substituindo o antigo sistema de ponderação e de um score geral, mantendo apenas os scores por grupo ADMET. Abaixo estão os links para a documentação completa.

---

## Para Começar:

<p align="center">
  <a href="URL-DA-SUA-WIKI/Instalação"><strong>Instalação</strong></a> &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="URL-DA-SUA-WIKI/Guia-Rápido"><strong>Guia Rápido de Uso</strong></a> &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="URL-DA-SUA-WIKI/Notas-de-Lançamento"><strong>Ver Notas das Versões</strong></a>
</p>
