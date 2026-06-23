<img width="1024" height="1536" alt="file_00000000e3dc720e898cbcb4d9ad5f20" src="https://github.com/user-attachments/assets/544bd41e-3d83-4494-8e40-7750684228d3" />

DOCUMENTAÇÃO DO MVP - CURRENT
Rede Social Minimalista de Identidade Cultural
Versão: 2.0 (Atualizada para Mobile Nativo Cross-Platform via Expo)

1. VISÃO DO PRODUTO
Conceito: Current é uma rede social minimalista focada em identidade cultural, estética e emocional. Ao invés de posts tradicionais, o usuário monta uma representação visual do que define seu momento atual: música favorita, filme favorito, jogo favorito, vibe atual, imagem do momento, etc.
O objetivo do aplicativo é criar:
Descoberta cultural
Exploração de perfis
Curadoria pessoal
Identidade visual viva

2. OBJETIVO DO MVP
O MVP existe estritamente para validar as seguintes hipóteses de engajamento:
Se usuários demonstram interesse e engajamento ao montar perfis culturais.
Se usuários retornam recorrentemente para atualizar seus itens favoritos.
Se usuários exploram organicamente perfis de outras pessoas.
Se a estética visual minimalista e limpa gera retenção de longo prazo.

3. PRINCÍPIOS DO PRODUTO
O aplicativo DEVE ser: Minimalista, contemplativo, elegante, visualmente limpo, fácil de navegar e totalmente focado em identidade pessoal.
O aplicativo NÃO deve ser: Barulhento, viciado em dopamina artificial, um clone do Instagram, um feed infinito de conteúdo, ou uma rede baseada em influencers e métricas de vaidade.

4. IDENTIDADE VISUAL
Referências de Design: Apple Music, Pinterest, Tumblr antigo, Letterboxd, VSCO e Nothing UI.
Direção Visual: Dark mode nativo por padrão, tipografia elegante e espaçada, uso massivo de espaço vazio (whitespace), cards grandes com bordas suaves arredondadas, glassmorphism leve, animações fluidas e layout baseado em Bento Grid. (Nota de implementação: Construído via Flexbox nativo / NativeWind devido à ausência de CSS Grid nativo no ecossistema mobile padrão).

5. PERFIL DO USUÁRIO
A estrutura central da página de perfil é composta por:
Avatar (Foto de perfil do usuário)
Username e Handle único (@username)
Bio curta e direta
Frame do Momento (Destaque visual superior)
Grade Bento contendo os blocos de Favoritos

6. FRAME DO MOMENTO
Conceito: Uma imagem de destaque único exibida proeminentemente no perfil. Ela serve diretamente para transmitir a atmosfera do usuário, definir uma emoção imediata e consolidar a identidade visual do perfil.
Regras de Negócio: Apenas UMA imagem ativa por vez. Não há suporte a galerias, carrosséis ou múltiplos uploads simultâneos.

7. FAVORITOS
Cada categoria aceita estritamente apenas UM item. Essa limitação intencional é parte essencial da identidade e da proposta de valor do aplicativo, forçando uma curadoria real ao invés de coleções infinitas. As categorias iniciais do MVP são:
Categoria
Escopo Visual do Bloco
 
Música
Título da faixa, artista e controlador de reprodução estético.
Filme
Pôster ou frame marcante em plano de fundo com o título.
Livro
Título da obra e autor correspondente.
Jogo
Título do jogo em destaque em bloco quadrado.
Lugar
Nome da cidade e país de referência.
Vibe Atual
Conceito descritivo em formato textual e estilizado (ex: "Cozy", "Melancólico").


8. FEED PRINCIPAL (CARDS DE TRANSIÇÃO)
O feed não utiliza posts ou publicações tradicionais. Ele baseia-se exclusivamente em Cards de Transição cronológicos que documentam as mudanças de gostos dos usuários que você segue.
Exemplo Prático: "Daniela mudou o Filme Favorito de [Interstellar] para [Perfect Blue]".
O feed existe estritamente para registrar evolução estética, mostrar mudanças, estimular a curiosidade social mútua e incentivar descobertas autênticas.

9. EXPLORAR E RETENÇÃO
A página Explorar permite a descoberta de novos perfis filtrando por usuários recentes, perfis aleatórios, categorias ou curadorias baseadas em Vibes específicas (ex: Cozy, Cyber, Melancólico, Retrô, Chuvoso, Urbano, Academia, Sci-fi, Madrugada).
A estratégia de retenção baseia-se na curiosidade social de acompanhar como as atmosferas visuais de amigos e criadores evoluem com o tempo, gerando um ciclo em que o usuário atualiza seus favoritos, aparece no feed alheio, e retorna para explorar novas curadorias.

10. FUNCIONALIDADES DO MVP
Autenticação: Login único via Google integrado ao Firebase Auth nativo.
Perfil: Criação e edição básica de perfil (Avatar, Bio, Frame do Momento).
Gerenciamento de Favoritos: Adicionar, editar e remover itens (com a trava lógica de um item por categoria).
Feed Cronológico: Exibição simplificada dos cartões de transição recentes.
Explorar: Listagem de usuários, navegação por vibes e amostragem aleatória.
Social Basico: Ações nativas de Seguir (Follow) e Deixar de seguir (Unfollow).

11. FUNCIONALIDADES FORA DO MVP (NÃO IMPLEMENTAR AGORA)
Estão expressamente fora do escopo inicial: Chat privado, seção de comentários, stories ou mídias efêmeras, vídeos de qualquer tipo, algoritmos de recomendação complexos, cálculo de compatibilidade percentual entre perfis, geração de snapshots compartilháveis automáticos, inteligência artificial, marketplace integrado ou histórico avançado de alterações antigas.

12. STACK TECNOLÓGICA DEFINITIVA
Camada
Tecnologia
Função / Justificativa
 
Ambiente Core
Expo (React Native) + TypeScript
Permite gerar aplicações 100% nativas para iOS e Android compartilhando a mesma base de código em JavaScript/TypeScript.
Estilização
NativeWind (Tailwind CSS)
Compila classes utilitárias clássicas do Tailwind para os estilos nativos do ecossistema mobile, garantindo agilidade no design.
Roteamento
Expo Router
Sistema avançado de navegação nativa baseado em arquivos físicos, espelhando a experiência de frameworks modernos da Web.
Recursos Nativos
expo-notifications & expo-image-picker
Módulos oficiais para controle de push notifications nativas multiplataforma e acesso facilitado à câmera e galeria do aparelho.
Offline Cache
@react-native-async-storage/async-storage
Armazenamento chave-valor local rápido no aparelho para salvar os dados básicos do perfil do usuário e viabilizar a experiência em modo offline.
Backend & Cloud
Firebase (Auth, Firestore, Storage)
Infraestrutura servidora completa responsável por autenticação, banco de dados NoSQL e armazenamento de arquivos (avatares e frames).
Build & Deploy
EAS (Expo Application Services)
Automação de compilação na nuvem para gerar os pacotes (.ipa para Apple App Store e .apk/.aab para Google Play Store).


13. ESTRUTURA DE PASTAS (EXPO ROUTER LAYOUT)
current-mobile/
├── app/                  # Sistema de rotas baseado em arquivos (Expo Router)
│   ├── _layout.tsx       # Layout raiz (Provedores globais, Firebase Context, Temas)
│   ├── auth.tsx          # Tela de Login unificado (Firebase Auth + Google)
│   └── (tabs)/           # Grupo de rotas com navegação inferior por abas nativas
│       ├── _layout.tsx   # Configuração e estilização das abas inferiores
│       ├── index.tsx     # Tela do Feed Principal (Cards de Transição)
│       ├── explore.tsx   # Tela Explorar (Navegação filtrada por vibes)
│       └── profile.tsx   # Tela de Perfil Pessoal (Bento Grid)
├── components/           # Componentes atômicos e modulares reaproveitáveis
├── hooks/                # Custom React Hooks (ex: useAuth, useOfflineCache)
├── services/             # Configuração inicial dos SDKs e chamadas ao Firestore
├── constants/            # Paleta de cores do Dark Mode e configurações de layout
├── types/                # Tipagens TypeScript (User, Favorite, Activity, Follow)
└── utils/                # Funções utilitárias auxiliares em geral



14. MODELAGEM INICIAL DO FIRESTORE
Estrutura NoSQL distribuída em coleções globais:
// Coleção: users
{
  "id": "string (UID do Firebase Auth)",
  "username": "string",
  "bio": "string",
  "avatarUrl": "string",
  "frameUrl": "string",
  "createdAt": "timestamp"
}

// Coleção: favorites
{
  "id": "string",
  "userId": "string",
  "category": "string (music | movie | book | game | place | vibe)",
  "title": "string",
  "subtitle": "string (opcional)",
  "imageUrl": "string (opcional)",
  "updatedAt": "timestamp"
}

// Coleção: activities (Cartões do Feed)
{
  "id": "string",
  "userId": "string",
  "type": "favorite_changed",
  "category": "string",
  "oldValue": "string",
  "newValue": "string",
  "createdAt": "timestamp"
}

// Coleção: follows
{
  "followerId": "string",
  "followingId": "string",
  "createdAt": "timestamp"
}



15. OTIMIZAÇÃO DE CUSTOS E EXPERIÊNCIA OFFLINE
Estratégia de Cache Inteligente: O aplicativo armazena localmente os dados do perfil atual e do feed através do AsyncStorage. Ao abrir, o app exibe a tela instantaneamente (modo offline funcional). Novas conexões ao Firestore ocorrem apenas para buscar registros criados após o último timestamp armazenado, mantendo a operação confortável dentro do free tier do Firebase.
Adicionalmente, os custos são controlados pela ausência total de uploads de vídeo, processamento de inteligência artificial pesada no servidor ou compressões complexas de imagem em tempo real.

16. LOOP PRINCIPAL DO PRODUTO E META DO MVP
O usuário abre o aplicativo e visualiza o feed de transições atualizado de forma instantânea.
Explora e descobre novas atmosferas visuais navegando na seção de Vibes.
Modifica um item de sua própria curadoria (ex: altera seu livro favorito).
Essa alteração aciona um gatilho automático que publica um cartão na coleção de atividades.
A modificação propaga-se organicamente para o feed dos seguidores, motivando visitas recorrentes.
Meta de Validação: Mensurar a retenção de usuários baseada unicamente no interesse genuíno por curadoria de estética cultural e identidade mútua mutável, sem apelo a gatilhos inflados de engajamento artificial.

