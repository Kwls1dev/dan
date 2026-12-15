<p align="center">
  <img src="./dan-hero.png" width="260" alt="Dan: pirâmide de nanobots em pixel art azul">
</p>
<h1 align="center">Dan | Agente pessoal de IA para Windows</h1>
<p align="center"><strong>Uma interface em pixel art para conversar, criar e executar tarefas no computador.</strong></p>
<p align="center">
  <a href="#edições">Edições</a> · <a href="#em-destaque">Em destaque</a> · <a href="#aparências">Aparências</a> · <a href="https://github.com/Kwls1dev/dan/releases">Releases</a>
</p>

## Edições

| Edição | Para quem | Onde roda a IA |
| :-- | :-- | :-- |
| **Dan Principal** | Quem quer o assistente completo no PC principal, com ferramentas, integrações e janelas próprias. | No PC principal, com os modelos e serviços configurados. |
| **Dan Lite** | Quem quer uma edição Windows independente, voltada a modelos locais mais leves. | No próprio PC. O protótipo também inclui geração experimental de imagem e 3D. |
| **Dan Client** | Quem quer acessar o Dan de outro Windows sem instalar os modelos nessa máquina. | No Dan Principal, via conexão privada pareada. |

> Este repositório está sendo preparado para receber o código e os instaladores. Uma função em desenvolvimento não é garantia de que já exista uma release pública.

## Em destaque

- **WhatsApp na janela do Dan.** Abra a conversa pelo nome e acompanhe o histórico numa janela com o visual do Dan, sem trazer o WhatsApp à frente. A gravação de mensagem de voz já teve teste real de envio. Anexos e estabilidade da reprodução de áudio ainda estão em validação.
- **Secretária digital.** Gmail e Outlook em modo de leitura. O Dan lista remetente e assunto dos não lidos para você escolher o que abrir. O resumo reúne compromissos, tarefas, previsão e manchetes.
- **Ferramentas na área de trabalho.** Use janelas do Dan para pesquisas e visualizações. A geração de imagens e objetos 3D é experimental e depende da edição e dos modelos instalados.
- **Abertura direta de sites.** A rota para sites comuns usa o navegador padrão do Windows, sem substituir a janela dedicada às integrações.
- **Acesso remoto pelo Client.** Um Windows secundário usa o Dan Principal como servidor. Pareamento e permissões são separados por dispositivo.

## Aparências

Os GIFs abaixo foram gerados com os renderizadores reais do Dan, sem capturar dados do desktop.

| Dan · Nanobots | Supernova | Grimório |
| :--: | :--: | :--: |
| <img src="./dan.gif" width="210" alt="Pirâmide de nanobots animada"> | <img src="./supernova.gif" width="210" alt="Galáxia em pixels animada"> | <img src="./grimorio.gif" width="210" alt="Grimório vivo animado"> |

| Simbionte | Orbe clássico |
| :--: | :--: |
| <img src="./symbiont.gif" width="210" alt="Simbionte animado"> | <img src="./orbe.gif" width="210" alt="Orbe clássico animado"> |

## Modelos do protótipo Lite

| Função | Família |
| :-- | :-- |
| Conversa e coordenação | Qwen3 1.7B e Qwen3 0.6B |
| Visão e código | Qwen3-VL 2B e Qwen2.5-Coder 1.5B |
| Memória e reconhecimento de voz | EmbeddingGemma e Parakeet INT8 |
| Imagem e reconstrução 3D | Stable Diffusion 1.5 e TripoSR, experimentais |

O Principal pode usar outras configurações. O Client usa os modelos do Principal; não mantém uma cópia própria dos pesos.

## Atualizações

O destino das novas versões é o [GitHub Releases](https://github.com/Kwls1dev/dan/releases). Cada edição terá seus próprios pacotes e notas. O canal atual continua ativo até a migração ser validada.

---

<sub>**Créditos e licença:** [EricTechPro](https://github.com/EricTechPro) é o criador do código original do [Jarvis](https://github.com/EricTechPro/jarvis). Dan é uma distribuição modificada e independente, não uma versão oficial do Jarvis. O código derivado está sob [GNU AGPL-3.0](./LICENSE); componentes de terceiros mantêm suas licenças.</sub>
