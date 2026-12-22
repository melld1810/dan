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

Único jeito de ganhar XP e subir de nível. A campanha tem 3 capítulos por bairro, com 4 missões conectadas em cada um. Complete-as na ordem e vença o confronto final para concluir o capítulo e abrir o próximo (também é preciso alcançar o nível exigido). Cada missão dá ouro, XP e 2 de honra; missões concluídas podem ser repetidas para ganhar recursos. Os chefes dão ouro, honra e XP de campanha. As missões não exigem um valor mínimo de defesa.

### Duelos

Valem **ouro e honra**, nunca XP. Ganhar dá ouro e honra; perder tira honra e devolve bem pouco ouro. As regras de honra:

- Vencer quem tem **mais** honra que você rende honra extra.
- Perder para quem tem **menos** honra custa honra extra.

Todo duelo **começa com a vida cheia**; não há regeneração passiva de vida. Os duelos são contra os adversários listados no Rank; use **Duelar** na tabela de nível ou escolha um desses adversários na aba Duelos. O painel mostra a especialidade militar, ataque, defesa, crítico, esquiva e arma, sem os percentuais de dano causado/recebido. Granadas equipadas têm 10% de chance por ataque do jogador de ativar uma vez no duelo, causando 20% do Ataque total; drones também ativam no máximo uma vez. Uma granada ou drone ativado consome o turno do jogador e o próximo ataque é do adversário. O item leva 3 segundos entre o lançamento e a explosão; durante o voo há som de ativação, e drones têm som contínuo de voo e explosão. O Drone FPV tem 15% de chance e causa 65% do Ataque total. Música e efeitos/cliques têm controles de volume separados (0–100) no topo. Três composições de guerra diferentes, sintetizadas no navegador, alternam aleatoriamente; cada faixa dura no máximo 88 segundos. A música começa após a primeira interação.

### Loja

Separada em duas vitrines independentes: **6 itens de combate** (armas, granadas e drones) e **6 equipamentos** (capacetes, coletes, máscaras, coturnos e acessórios). Cada vitrine tem seu próprio botão para renovar. Para testes, todos os itens aparecem como comuns e têm chance uniforme de oferta; itens acima do nível do jogador aparecem bloqueados. Ao renovar, os status das ofertas são calculados pelo nível atual. Ao comprar, o item mantém esses status mesmo quando o personagem sobe de nível; ofertas renovadas depois usam o nível novo. Comprar manda o item direto para o inventário.

### Interface

Na aba principal **Interface**, o personagem e o inventário ficam à esquerda; à direita, os itens são separados em **Equipamento** e **Equipamento de combate**. O equipamento de combate inclui um slot visual de munição, ainda sem efeito no combate. O inventário começa com **10 espaços**; cada espaço extra custa **5.000 ouros**, até o limite de 25. Ao equipar, o item sai do inventário e não ocupa espaço. Arraste-o de volta para um espaço livre para guardá-lo novamente. Você começa com **3 pontos de habilidade** e recebe mais **3 por nível**, para distribuir nessa aba.

Na criação, escolha uma **Especialidade Militar**: **Soldado** (+10% dano, −70% dano recebido), **Sniper** (+50%, −10%), **Engenheiro** (+35%, −25%) ou **Médico** (+20%, −5%). Esses bônus se aplicam nos duelos e aparecem nos status da Interface como “Especialidade militar”. Capacetes e coturnos têm cores e silhuetas próprias para cada modelo. A personalização inclui novos penteados, tons de cabelo e uniformes em rosa antigo, vinho, lilás e azul-claro. O atalho **Perfil** foi removido.

### Rank

Três listas lado a lado — **level, ouro e honra** — com oito rivais da cidade e você. Os adversários da tabela de nível têm o botão **Duelar**; somente esses rivais podem ser desafiados. Sua linha fica destacada, e os três primeiros lugares ganham medalha.

## Equipamentos

| Categoria | Exemplos |
|---|---|
| Armas (25 + 2 lendárias) | Mauser M/71, Gewehr 98, Luger P08, Mauser C96, Walther P38/PPK, TT-33, Mosin-Nagant, DP-28, PPS-43, MP40, M1 Garand, StG 44 |
| Capacetes | Brodie (1ª Guerra), Capacete de Aço M1, Capacete de Franco-Atirador, Capacete de Comando (lendário), cada um com sprite e cor próprios |
| Coletes | Algodão, Couro, Aço, à Prova de Balas, Balístico de Elite (lendário) |
| Máscaras de gás | MK-1, M2A2, Máscara de Caveira, com sprites e cores distintos |
| Granadas | Mills, MK 2, Granada de Cabo, com sprites e cores distintos; 10% de chance de ativar uma vez no duelo e causar 20% do Ataque após 3 segundos |
| Drones | Reconhecimento, Assalto, Veterano e FPV; o FPV usa a imagem fornecida, tem 15% de chance de ativar uma vez no duelo e causar 65% do Ataque |
| Coturnos | Amarração, Trincheira, Paraquedista, Assaltos (lendário), com sprites e cores próprios |
| Acessórios | Soco-inglês com arte de manopla, Relógio de ouro, Charuto, Anel do Padrinho |

**As duas lendárias:** Red 9 de Trincheira (1ª Guerra, nível 40) e PPSh-41 Dourada (2ª Guerra, nível 70). As fardas ganharam correame, cartucheiras, perneiras e silhuetas inspiradas nas referências das duas guerras.

Os status das ofertas são calculados no nível do jogador no momento da renovação da respectiva loja. A oferta mantém esses valores até a próxima renovação; ao comprar, o item fica com os status da oferta e não cresce só porque o personagem subiu de nível.

## Atributos

| Atributo | Efeito por ponto |
|---|---|
| Força | +4 de ataque |
| Físico | +15 de vida, ajustado pela função (Soldado +25,5; Sniper +16,5; Engenheiro +18,75; Médico +15,75) |
| Sorte | +0,5% de chance de crítico (máximo 60%) |
| Tenacidade | +0,5% de chance de esquiva (máximo 40%) |

No nível 1, os atributos começam com **10 Força, 10 Físico, 3 Sorte e 3 Tenacidade**, além de **3 pontos de habilidade disponíveis**. Você ganha mais **3 por nível**, até o **nível 1000**. Distribua-os pela aba **Interface**. A função ajusta a vida recebida por ponto de Físico; seus bônus de dano também se aplicam à Força durante os duelos. Os emblemas identificam cada atributo e os status dos itens mostram o nome completo do efeito.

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
- Personagens, armas e equipamentos usam ilustrações vetoriais SVG feitas em código, com uniformes, capacetes e silhuetas inspirados na 1ª e na 2ª Guerra.
- O combate usa clarões, rastros de projéteis, faíscas e fumaça. As três trilhas e os efeitos são sintetizados pela Web Audio API, sem arquivos de áudio externos.
- O progresso é salvo no `localStorage` do navegador. Se o estoque da loja estiver ausente ou vazio ao carregar, um novo estoque é gerado automaticamente.

## Próximos passos sugeridos

- Mais efeitos visuais e melhorias para as unidades de drone.
- Mais uniformes, insígnias e cenários de batalha inspirados nas duas guerras.
- Missões com tempo, gangues e PvP de verdade.
- Ajuste fino do balanceamento (preços, dano e XP são um primeiro chute).
