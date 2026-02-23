# Galeria Lubalu VR: Nutrição e Expansão 

Primeiro projeto de ambiente virtual imersivo desenvolvido para a Etapa 1 do módulo Metaverso no curso Web 3.0 Residência em TIC 29. 

Construí esse espaço para propor uma narrativa entre duas forças essenciais e duais em minha vivência: 
De um lado, a **Nutrição** (o que me nutre e inspira, o retorno à terra, a regeneração, a ancestralidade). Do outro, a **Expansão** (os novos caminhos, a Web3, a descentralização, o código e o ciberespaço).

## Especificações Técnicas e Notas de Desenvolvimento
- **Engine:** Unity 6 (6000.3.7f1)
- **Plataforma de Build:** Android (Configurado para Meta Quest)
- **Pacotes Principais:** XR Interaction Toolkit (3.3.1)
- **Limitação de Hardware:** Projeto desenvolvido em um MacBook (macOS). Devido às restrições do sistema operacional com simuladores VR, não foi possível realizar o teste de jogabilidade (playtest) diretamente na engine.

## Cenário e Composição das Salas
Optei por uma arquitetura em formato de "T" para guiar a narrativa visual, dividindo o espaço em dois polos de contraste direto:

- **Sala Nutrição (Esquerda):** Acolhe o visitante com tons terrosos. O espaço reflete a minha vivência no mundo orgânico e a minha forte ligação com a natureza, o Cerrado e a agroecologia.
- **Sala Expansão (Direita):** Traz o lado tech da minha pesquisa na Web3 e minha formação em design. O ambiente funciona como uma galeria interativa onde as paredes exibem obras do meu acervo visual, desenvolvidas com ilustração, colagem digital e IA.

## Interações Configuradas (XR)
Para dar vida ao espaço, estruturei os seguintes experimentos interativos:
- **Locomoção:** *Continuous Move* e *Locomotion System* ativos no XR Origin para o visitante poder explorar a galeria livremente.
- **Telão de Vídeo (Sala Expansão):** Interação de clique (*Select Entered*) executando a função `VideoPlayer.Play()` através do XR Simple Interactable, projetado com uma capa estática para manter a estética do ambiente antes do play.
- **Laptop Holográfico (Sala Expansão):** Interação por aproximação (*Hover Entered/Exited*). Ao passar o mouse ou apontar o controle, uma tela salta em formato de holograma (ativada via `SetActive`), ampliando informações sobre mim e minha trajetória.

**Desenvolvido por:** Carol Lubalu