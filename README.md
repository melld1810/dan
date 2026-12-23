# Império da Rua

Jogo de navegador no estilo RPG de crime e gangues, com missões, duelos animados, loja rotativa e equipamentos de época das Guerras Mundiais.

O jogo usa `index.html` e imagens de cenário em `assets/`. Pode ser aberto pelo GitHub Pages ou localmente, desde que a pasta `assets` fique junto do HTML. Não precisa instalar nada nem rodar servidor; o progresso fica salvo no próprio navegador.

Na entrada, escolha nome, país e aparência do personagem. A data de nascimento é opcional e fica apenas neste navegador. A arte do personagem usa um estilo de soldado cartunesco, com cabeça um pouco menor e corpo mais alongado. É possível escolher modelo e cor do capacete, cor da farda e acessórios como óculos, medalhas visíveis, granadas, rádio, mochila ou um drone que voa ao lado do personagem. Gênero, cabelo e tom de pele também podem ser personalizados; editar a aparência depois de começar custa 5.000 ouros.

## Como abrir

1. Baixe o projeto completo, incluindo a pasta `assets`.
2. Abra `index.html` no navegador ou acesse o GitHub Pages.

## Como jogar

**Você é um capanga subindo na rua.** Começa como gângster de chapéu fedora e vai trocando de farda conforme sobe de nível e compra equipamento.

### Missões

Único jeito de ganhar XP e subir de nível. A campanha tem 3 capítulos por bairro, com 4 missões conectadas em cada um. Cada missão comum agora é um combate: vença para receber ouro, XP e 2 de honra e avançar; na derrota, não recebe recompensa nem conclui a etapa, podendo tentar novamente. Não há defesa mínima para iniciar; o dano recebido é reduzido pela especialidade militar, além da defesa-base do personagem. Complete as missões na ordem e vença o confronto final para concluir o capítulo e abrir o próximo (também é preciso alcançar o nível exigido). Os chefes dão ouro, honra e XP de campanha.

### Duelos

Valem **ouro e honra**, nunca XP. Ganhar dá ouro e honra; perder tira honra e devolve bem pouco ouro. As regras de honra:

- Vencer quem tem **mais** honra que você rende honra extra.
- Perder para quem tem **menos** honra custa honra extra.

Todo duelo **começa com a vida cheia**; não há regeneração passiva de vida. Os duelos são contra os adversários listados no Rank; use **Duelar** na tabela de nível ou escolha um desses adversários na aba Duelos. O painel mostra a especialidade militar, ataque, defesa, crítico, esquiva e arma, sem os percentuais de dano causado/recebido. Granadas equipadas têm 10% de chance por ataque do jogador de ativar uma vez no duelo, causando 20% do Ataque total; drones também ativam no máximo uma vez. Uma granada ou drone ativado consome o turno do jogador; o oponente só ataca depois da explosão e de mais 0,5 segundo. O item leva 3 segundos entre o lançamento e a explosão; durante o voo há som de ativação, e drones têm som contínuo de voo. A explosão combina estalo, grave, reverberação e detritos sintetizados no navegador. O Drone FPV tem 15% de chance e causa 65% do Ataque total. Música e efeitos/cliques têm controles de volume separados (0–100) no topo. Três composições de guerra diferentes, sintetizadas no navegador, alternam aleatoriamente; cada faixa dura no máximo 88 segundos. A música começa após a primeira interação.

### Loja

Separada em duas vitrines independentes: **6 itens de combate** (armas, granadas e drones) e **6 equipamentos** (capacetes, coletes, máscaras, coturnos e acessórios). Cada vitrine tem seu próprio botão para renovar. Não há exigência de nível para comprar ou equipar itens. Para testes, todos aparecem como comuns e têm chance uniforme de oferta. Bônus antes exibidos como Ataque ou Vida agora são pontos de habilidade de **Força** ou **Físico** e são aplicados conforme a especialidade; Sorte e Tenacidade também são exibidas em pontos. Ao renovar, os status das ofertas são calculados pelo nível atual; ao comprar, o item mantém esses valores mesmo quando o personagem sobe de nível. Os status usam cores mais suaves e maior legibilidade. Equipamentos não concedem defesa. Comprar manda o item direto para o inventário. O Drone FPV custa mais que os outros drones.

### Interface

Na aba principal **Interface**, o personagem e o inventário ficam à esquerda; à direita, os itens são separados em **Equipamento** e **Equipamento de combate**. Passe o cursor sobre um item equipado para ver seus bônus. Itens comprados podem ser vendidos pelo botão no inventário ou equipamento por **50% do preço realmente pago**; itens aguardando espaço também podem ser vendidos, e o item inicial gratuito não é vendável. Apenas Engenheiros podem equipar uma granada e um drone ao mesmo tempo; as outras especialidades escolhem um dos dois. O equipamento de combate inclui um slot visual de munição, ainda sem efeito no combate. O inventário começa com **10 espaços**; cada espaço extra custa **5.000 ouros**, até o limite de 25. Ao equipar, o item sai do inventário e não ocupa espaço. Arraste-o de volta para um espaço livre para guardá-lo novamente. Você começa com **3 pontos de habilidade** e recebe mais **3 por nível**, para distribuir nessa aba.

Na criação, escolha uma **Especialidade Militar**. Cada mira azul ou coração completo vale 10%; cada meio ícone vale 5%. **Soldado** (+10% ataque, +70% defesa), **Sniper** (+50%, +10%), **Engenheiro** (+35%, +25%) e **Médico** (+20%, +15%). A especialidade também ajusta o ganho por ponto de habilidade: Força concede +4,4/+6/+5,4/+4,8 de ataque (Soldado/Sniper/Engenheiro/Médico) e Físico concede +25,5/+16,5/+18,75/+17,25 de vida. Os bônus afetam todos os combates: duelos, missões comuns e confrontos finais da campanha. O nome deve ter de 2 a 18 letras ou números, sem caracteres especiais, e nomes ofensivos são recusados. Capacetes e coturnos têm cores e silhuetas próprias para cada modelo. A personalização inclui novos penteados, tons de cabelo e uniformes em rosa antigo, vinho, lilás e azul-claro. O atalho **Perfil** foi removido.

### Rank

Três listas lado a lado — **level, ouro e honra** — com oito rivais da cidade e você. Clique no nome de qualquer participante para abrir seu perfil, com personagem, especialidade militar, arma e equipamentos. Cada rival recebe uma aparência exclusiva e uma especialidade atribuída aleatoriamente, mantidas entre partidas; os bônus da especialidade também afetam seus duelos. Os adversários podem ser desafiados pelo botão **Duelar** na tabela de nível ou no perfil; somente esses rivais podem ser desafiados. Sua linha fica destacada, e os três primeiros lugares ganham medalha.

## Equipamentos

| Categoria | Exemplos |
|---|---|
| Armas (25 + 2 lendárias) | Mauser M/71, Gewehr 98, Luger P08, Mauser C96, Walther P38/PPK, TT-33, Mosin-Nagant, DP-28, PPS-43, MP40, M1 Garand, StG 44 |
| Capacetes | Brodie (1ª Guerra), Capacete de Aço M1, Capacete de Franco-Atirador, Capacete de Comando (lendário), cada um com sprite e cor próprios |
| Coletes | Algodão, Couro, Aço, à Prova de Balas, Balístico de Elite (lendário) |
| Máscaras de gás | MK-1, M2A2, Máscara de Caveira, com sprites e cores distintos |
| Granadas | Mills, MK 2, Granada de Cabo, com sprites e cores distintos; 10% de chance de ativar uma vez no duelo e causar 20% do Ataque após 3 segundos |
| Drones | Reconhecimento, Assalto, Veterano e FPV; o FPV usa a imagem fornecida, é o drone mais caro e tem 15% de chance de ativar uma vez no duelo e causar 65% do Ataque |
| Coturnos | Amarração, Trincheira, Paraquedista, Assaltos (lendário), com sprites e cores próprios |
| Acessórios | Soco-inglês com arte de manopla, Relógio de ouro, Charuto, Anel do Padrinho |

**As duas lendárias:** Red 9 de Trincheira (1ª Guerra, nível 40) e PPSh-41 Dourada (2ª Guerra, nível 70). As fardas ganharam correame, cartucheiras, perneiras e silhuetas inspiradas nas referências das duas guerras.

Os status das ofertas são calculados no nível do jogador no momento da renovação da respectiva loja. Os pontos de Sorte e Tenacidade também crescem de acordo com o nível usado pela oferta. Ao comprar, o item mantém os status calculados naquele momento e não cresce só porque o personagem subiu de nível. Nenhum item concede defesa; a redução de dano vem da especialidade militar.

## Atributos

| Atributo | Efeito por ponto |
|---|---|
| Força | +4,4/+6/+5,4/+4,8 de ataque por ponto (Soldado/Sniper/Engenheiro/Médico) |
| Físico | +25,5/+16,5/+18,75/+17,25 de vida por ponto (Soldado/Sniper/Engenheiro/Médico) |
| Sorte | +0,015% de chance de crítico por ponto (máximo 60%) |
| Tenacidade | +0,015% de chance de esquiva por ponto (máximo 40%) |

No nível 1, os atributos começam com **10 Força, 10 Físico, 3 Sorte e 3 Tenacidade**, além de **3 pontos de habilidade disponíveis**. Você ganha mais **3 por nível**, até o **nível 1000**. Distribua-os pela aba **Interface**. Todos os tipos de item podem conceder pontos de Força ou Físico, calculados pelo nível da oferta e aplicados com os ganhos da especialidade militar. Capacetes, coletes, máscaras, coturnos e acessórios também podem conceder pontos de Sorte ou Tenacidade; armas, drones e granadas não concedem esses dois atributos. Nenhum item dá defesa. Cada ponto de Sorte aumenta o crítico em **0,015%** e cada ponto de Tenacidade aumenta a esquiva em **0,015%**, tanto os pontos de habilidade quanto os equipamentos. Esses efeitos valem em todos os combates. Os emblemas identificam cada atributo e os status dos itens mostram o nome completo do efeito e seus pontos.

**Energia é infinita** nesta versão: missões e duelos não gastam energia. A barra do topo mostra uma lata, a quantidade atual e o tempo para o próximo ponto de regeneração (ou ∞ enquanto a energia for infinita).

## Rivais

Os oito rivais seguem a ordem das guerras:

- **1ª Guerra** (cáqui, capacete Brodie, rifle): Zé Navalha, Tonhão, Dona Cida, Lobo
- **2ª Guerra** (verde-oliva, capacete de aço, submetralhadora): Doutor Sombra, Caveira
- **Comandantes** (capote longo, dragonas e fivela dourada): Baronesa, O Padrinho

Cada um tem marca própria — cicatriz, olhos vermelhos, óculos escuros, máscara, bigode branco.

## Detalhes técnicos

- HTML, CSS e JavaScript puros, sem dependências. Os sete fundos de batalha ficam em `assets/` e são escolhidos aleatoriamente para a interface e para cada duelo.
- A tela de criação e o interior do jogo usam camadas escuras sobre os fundos para manter a leitura.
- Personagens, armas e equipamentos usam ilustrações vetoriais SVG feitas em código, com detalhes mecânicos aprimorados nas armas e silhuetas inspiradas na 1ª e na 2ª Guerra.
- O combate usa clarões, rastros de projéteis, faíscas e fumaça. As três trilhas e os efeitos são sintetizados pela Web Audio API, sem arquivos de áudio externos.
- O progresso é salvo no `localStorage` do navegador. Se o estoque da loja estiver ausente ou vazio ao carregar, um novo estoque é gerado automaticamente.

## Próximos passos sugeridos

- Mais efeitos visuais e melhorias para as unidades de drone.
- Mais uniformes, insígnias e cenários de batalha inspirados nas duas guerras.
- Missões com tempo, gangues e PvP de verdade.
- Ajuste fino do balanceamento (preços, dano e XP são um primeiro chute).
