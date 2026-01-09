# 🏗️ REORGANIZAÇÃO COMPLETA - INSTANT ART MUSE

## 📁 NOVA ESTRUTURA DE PASTAS

```
instant-art-muse/
│
├── 📂 src/
│   │
│   ├── 📂 app/                          # Configuração principal da aplicação
│   │   ├── App.tsx                      # Componente raiz
│   │   ├── router.tsx                   # Configuração de rotas
│   │   └── providers.tsx                # Context Providers
│   │
│   ├── 📂 features/                     # Features organizadas por domínio
│   │   │
│   │   ├── 📂 home/                     # Feature: Página inicial
│   │   │   ├── components/
│   │   │   │   ├── HeroSection.tsx
│   │   │   │   ├── CategorySection.tsx
│   │   │   │   ├── PricingSection.tsx
│   │   │   │   └── index.ts
│   │   │   ├── HomePage.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 design/                   # Feature: Criação de designs
│   │   │   ├── components/
│   │   │   │   ├── DesignForm/
│   │   │   │   │   ├── DesignForm.tsx
│   │   │   │   │   ├── FormFields.tsx
│   │   │   │   │   ├── CategorySelector.tsx
│   │   │   │   │   ├── StyleSelector.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   ├── GeneratingView/
│   │   │   │   │   ├── GeneratingView.tsx
│   │   │   │   │   ├── ProgressBar.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useDesignForm.ts
│   │   │   │   └── useDesignValidation.ts
│   │   │   ├── types/
│   │   │   │   └── design.types.ts
│   │   │   ├── utils/
│   │   │   │   ├── validation.ts
│   │   │   │   └── templates.ts
│   │   │   ├── CreateDesignPage.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 results/                  # Feature: Visualização de resultados
│   │   │   ├── components/
│   │   │   │   ├── ResultsGallery/
│   │   │   │   │   ├── ResultsGallery.tsx
│   │   │   │   │   ├── DesignCard.tsx
│   │   │   │   │   ├── DesignActions.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   ├── ErrorView/
│   │   │   │   │   ├── ErrorView.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   └── useDesignDownload.ts
│   │   │   ├── ResultsPage.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 history/                  # Feature: Histórico de designs
│   │   │   ├── components/
│   │   │   │   ├── HistoryList.tsx
│   │   │   │   ├── HistoryCard.tsx
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   └── useDesignHistory.ts
│   │   │   ├── HistoryPage.tsx
│   │   │   └── index.ts
│   │   │
│   │   └── 📂 favorites/                # Feature: Favoritos
│   │       ├── components/
│   │       │   ├── FavoritesList.tsx
│   │       │   └── index.ts
│   │       ├── hooks/
│   │       │   └── useFavorites.ts
│   │       ├── FavoritesPage.tsx
│   │       └── index.ts
│   │
│   ├── 📂 shared/                       # Código compartilhado entre features
│   │   │
│   │   ├── 📂 components/               # Componentes reutilizáveis
│   │   │   ├── ui/                      # Componentes de UI básicos
│   │   │   │   ├── Button/
│   │   │   │   ├── Card/
│   │   │   │   ├── Input/
│   │   │   │   ├── Modal/
│   │   │   │   ├── Spinner/
│   │   │   │   └── index.ts
│   │   │   ├── layout/                  # Componentes de layout
│   │   │   │   ├── Header/
│   │   │   │   │   ├── Header.tsx
│   │   │   │   │   ├── Navigation.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   ├── Footer/
│   │   │   │   │   ├── Footer.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   ├── PageLayout/
│   │   │   │   │   ├── PageLayout.tsx
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 hooks/                    # Custom hooks compartilhados
│   │   │   ├── useLocalStorage.ts
│   │   │   ├── useDebounce.ts
│   │   │   ├── useMediaQuery.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 types/                    # TypeScript types globais
│   │   │   ├── common.types.ts
│   │   │   ├── api.types.ts
│   │   │   └── index.ts
│   │   │
│   │   └── 📂 constants/                # Constantes da aplicação
│   │       ├── routes.ts
│   │       ├── config.ts
│   │       └── index.ts
│   │
│   ├── 📂 services/                     # Camada de serviços
│   │   │
│   │   ├── 📂 ai/                       # Serviços de IA
│   │   │   ├── 📂 providers/            # Provedores de IA
│   │   │   │   ├── openai/
│   │   │   │   │   ├── openai.service.ts
│   │   │   │   │   ├── openai.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── stability/
│   │   │   │   │   ├── stability.service.ts
│   │   │   │   │   ├── stability.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── anthropic/
│   │   │   │   │   ├── anthropic.service.ts
│   │   │   │   │   ├── anthropic.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   ├── design-generator.service.ts    # Serviço principal de geração
│   │   │   ├── prompt-optimizer.service.ts    # Otimização de prompts
│   │   │   ├── template-manager.service.ts    # Gerenciador de templates
│   │   │   ├── ai.types.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 storage/                  # Serviços de armazenamento
│   │   │   ├── local-storage.service.ts
│   │   │   ├── session-storage.service.ts
│   │   │   ├── cache.service.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 api/                      # Serviços de API externa
│   │   │   ├── api-client.service.ts
│   │   │   ├── interceptors.ts
│   │   │   └── index.ts
│   │   │
│   │   └── 📂 analytics/                # Serviços de analytics
│   │       ├── analytics.service.ts
│   │       ├── events.ts
│   │       └── index.ts
│   │
│   ├── 📂 store/                        # Gerenciamento de estado global
│   │   ├── 📂 slices/
│   │   │   ├── app.slice.ts            # Estado geral da aplicação
│   │   │   ├── design.slice.ts         # Estado de designs
│   │   │   ├── history.slice.ts        # Estado de histórico
│   │   │   └── user.slice.ts           # Estado do usuário
│   │   ├── store.ts                     # Configuração da store
│   │   ├── hooks.ts                     # Hooks tipados
│   │   └── index.ts
│   │
│   ├── 📂 lib/                          # Bibliotecas e utilitários
│   │   ├── 📂 utils/                    # Funções utilitárias
│   │   │   ├── format.ts               # Formatação de dados
│   │   │   ├── validation.ts           # Validações gerais
│   │   │   ├── date.ts                 # Manipulação de datas
│   │   │   ├── string.ts               # Manipulação de strings
│   │   │   ├── file.ts                 # Manipulação de arquivos
│   │   │   └── index.ts
│   │   │
│   │   ├── 📂 helpers/                  # Funções auxiliares
│   │   │   ├── error-handler.ts
│   │   │   ├── logger.ts
│   │   │   ├── retry.ts
│   │   │   └── index.ts
│   │   │
│   │   └── 📂 constants/                # Constantes de biblioteca
│   │       ├── templates.ts
│   │       ├── categories.ts
│   │       └── index.ts
│   │
│   ├── 📂 config/                       # Configurações da aplicação
│   │   ├── env.ts                       # Variáveis de ambiente
│   │   ├── api.config.ts                # Configuração de APIs
│   │   ├── theme.config.ts              # Configuração de tema
│   │   └── index.ts
│   │
│   ├── 📂 assets/                       # Assets estáticos
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── 📂 styles/                       # Estilos globais
│   │   ├── globals.css
│   │   ├── variables.css
│   │   └── themes/
│   │
│   ├── main.tsx                         # Entry point
│   └── vite-env.d.ts
│
├── 📂 public/                           # Arquivos públicos
│   ├── favicon.ico
│   └── robots.txt
│
├── 📂 tests/                            # Testes
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── 📂 docs/                             # Documentação
│   ├── ARCHITECTURE.md
│   ├── API.md
│   └── CONTRIBUTING.md
│
├── .env.example                         # Exemplo de variáveis de ambiente
├── .env.local                           # Variáveis locais (não commitar)
├── .gitignore
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## 📐 PRINCÍPIOS DA ARQUITETURA

### 1. **Feature-Based Organization**
Cada feature é autocontida com seus próprios:
- Componentes
- Hooks
- Types
- Utils
- Pages

### 2. **Separation of Concerns**
- **Features:** Lógica de negócio específica
- **Shared:** Código reutilizável
- **Services:** Comunicação externa
- **Store:** Estado global
- **Lib:** Utilitários puros

### 3. **Dependency Flow**
```
features → shared → services → lib
   ↓         ↓         ↓        ↓
  store ←   store ←   store ← config
```

### 4. **Colocation**
Código relacionado fica próximo:
```
design/
  ├── components/       ← UI da feature
  ├── hooks/            ← Lógica da feature
  ├── types/            ← Tipos da feature
  └── utils/            ← Utils da feature
```

### 5. **Index Files**
Cada pasta tem `index.ts` para exports limpos:
```typescript
// features/design/components/index.ts
export { DesignForm } from './DesignForm';
export { GeneratingView } from './GeneratingView';

// Usar como:
import { DesignForm, GeneratingView } from '@/features/design/components';
```

---

## 🎯 BENEFÍCIOS DA NOVA ESTRUTURA

### ✅ Escalabilidade
- Adicionar features sem impactar outras
- Crescimento organizado
- Fácil de encontrar código

### ✅ Manutenibilidade
- Responsabilidades claras
- Código colocado logicamente
- Fácil de modificar

### ✅ Testabilidade
- Componentes isolados
- Services mockáveis
- Testes organizados

### ✅ Colaboração
- Múltiplos devs sem conflitos
- Onboarding mais rápido
- Code review mais fácil

### ✅ Performance
- Code splitting natural
- Lazy loading por feature
- Imports otimizados

---

## 🔄 MAPEAMENTO: ANTIGA → NOVA

| Arquivo Antigo | Nova Localização | Motivo |
|----------------|------------------|--------|
| `Index.tsx` | `app/App.tsx` | Entry point da aplicação |
| `Header.tsx` | `shared/components/layout/Header/` | Componente de layout |
| `HeroSection.tsx` | `features/home/components/` | Específico da home |
| `CategorySection.tsx` | `features/home/components/` | Específico da home |
| `DesignForm.tsx` | `features/design/components/DesignForm/` | Feature de design |
| `ResultsGallery.tsx` | `features/results/components/ResultsGallery/` | Feature de resultados |
| `PricingSection.tsx` | `features/home/components/` | Específico da home |
| `Footer.tsx` | `shared/components/layout/Footer/` | Componente de layout |

---

## 🚀 PRÓXIMOS PASSOS

Esta é a estrutura proposta. Na próxima etapa, vou:

1. Criar todos os arquivos na nova estrutura
2. Migrar código existente
3. Adicionar novos arquivos necessários
4. Configurar imports
5. Garantir que nada quebre

Você aprova esta estrutura ou quer alguma modificação?
