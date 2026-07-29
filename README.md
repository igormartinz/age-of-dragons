# ⚔️ Age of Dragons

## Sobre o Projeto

Age of Dragons é um jogo de combate por turnos com estética medieval. O jogador assume o papel de um guerreiro medieval e enfrenta diferentes dragões utilizando ataques, magia e cura em um sistema de combate por turnos inspirado em RPGs.

---

## Tecnologias Utilizadas

- HTML5
- CSS3
- Bootstrap
- JavaScript
- D&D 5e API
- Git
- Vercel

---

## Como Executar

Este projeto não possui dependências. Para executar:

1. Clone o repositório
2. Abra a pasta do projeto
3. Abra o arquivo `index.html` no navegador

Navegue para as outras página a partir da página `index.html`

## Estrutura de Arquivos

```
age-of-dragons/   
|   
|-- index.html     # Página inicial do jogo   
|-- page/          # Pasta com páginas do projeto   
|     |-- preCombat.html   
|     |-- combat.html   
|     |-- resultCombat.html   
|   
|-- css/           # Pasta de arquivos com estilização visual do projeto   
|-- js/            # Lógica central do jogo, integração com API  
|-- img/           # Imagens presentes no projeto
|-- svg/           # Icones presentes no projeto
|-- README.md      # Informações e instruções do projeto   
```

## Endpoints da API utilizados

Os endpoints abaixo pertencem à [D&D 5e API](https://www.dnd5eapi.co/).

- `GET /api/monsters` Lista todos os monstros presentes na API
- `GET /api/monsters/{index}` Busca os detalhes completos de um monstro
- `GET /api/spells` Lista todas as magias presentes na API
- `GET /api/spells/{index}` Busca os detalhes completos de uma magia

## Padrão de Commits e Branches

**Commits**

Utilizar o padrão de **Conventional Commits**.

Tipos utilizados:

- `feat:` - Nova funcionalidade
- `fix:` - Correção de bug
- `docs:` - Documentação

**Branches**

- `main` - Deploy do projeto
- `homologacao` - Teste de novas funcionalidades
- `feature/nome` - Criação de nova funcionalidade
- `fix/nome` - Correção de bugs
- `docs/nome` - Alteração de documentação

## Links

Repositorio: [Age of Dragons | GitHub](https://github.com/igormartinz/age-of-dragons)  
Deploy: [Age of Dragons | Vercel](https://age-of-dragons-web.vercel.app/)  
Figma: [Age of Dragons | Figma](https://www.figma.com/design/TT2iAX48RQecbv7A6A0vIx/Age-of-Dragons?node-id=1-3&p=f&t=R5LZoH55j1r1MeNi-0)   