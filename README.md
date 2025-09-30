# 🏫 Sunnydale School - Website

Exercício do capítulo 4, curso dde HTML NetAcad. 
Uma página web moderna e interativa para a Sunnydale School, desenvolvida com foco em design responsivo, experiência do usuário e acessibilidade.

## 🌟 Características

### 🎨 Design Moderno
- **Paleta de cores vibrante**: Azul (#2E86AB), Amarelo (#FFF8DC) e Laranja (#F18F01)
- **Gradientes suaves** e efeitos visuais elegantes
- **Layout responsivo** que se adapta a diferentes dispositivos
- **Tipografia otimizada** para legibilidade

### 🔄 Elementos Interativos
- **Cards com efeito flip 3D**: Hover para revelar informações detalhadas
- **Menu flutuante retrátil**: Navegação discreta e intuitiva
- **Botão "voltar ao topo"**: Aparece automaticamente durante o scroll
- **Smooth scrolling**: Transições suaves entre seções

### 📱 Funcionalidades
- **Navegação inteligente**: Highlight automático da seção atual
- **Controles por teclado**: Suporte à tecla ESC para fechar menus
- **Click outside**: Fecha menu automaticamente ao clicar fora
- **Mobile-first**: Otimizado para dispositivos móveis

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: 
  - Flexbox e Grid Layout
  - Gradientes e animações CSS
  - Media queries para responsividade
  - Transform 3D para efeitos flip
- **JavaScript Vanilla**: 
  - Manipulação do DOM
  - Event listeners
  - Scroll detection
  - Smooth scrolling

## 📂 Estrutura do Projeto

```
SunnydaleSchool/
├── index.html          # Página principal
├── README.md            # Documentação do projeto
└── assets/             # (Futuras imagens locais)
```

## 🚀 Como Usar

### 1. Clone o repositório
```bash
git clone https://github.com/MARISTELAOLIVEIRA/SunnydaleSchool.git
cd SunnydaleSchool
```

### 2. Abra no navegador
```bash
# Opção 1: Abrir diretamente
open index.html

# Opção 2: Servidor local (Python)
python -m http.server 8000

# Opção 3: Servidor local (Node.js)
npx serve .
```

### 3. Acesse
Abra seu navegador e vá para:
- `file:///caminho/para/index.html` (abertura direta)
- `http://localhost:8000` (servidor local)

## 🎯 Seções da Página

### 🏠 Header
- Logo e título da escola
- Imagem de fundo com overlay
- Texto de boas-vindas

### 📸 Galeria Interativa
- Cards com imagens do Unsplash
- Efeito flip 3D no hover
- Informações detalhadas no verso

### 🎯 Nossa Missão
- Descrição da filosofia educacional
- Card interativo com detalhes da metodologia

### 📅 Próximos Eventos
- Lista de eventos escolares
- Cards específicos para cada evento
- Datas destacadas

### 📞 Contato
- Informações de contato organizadas
- Email, telefone e endereço
- Layout em cards responsivos

## 🔧 Funcionalidades Técnicas

### Menu Retrátil
```javascript
// Toggle do menu
function toggleMenu() {
    // Controla visibilidade do menu
    // Animações CSS coordenadas
}
```

### Scroll Inteligente
```javascript
// Detecção de scroll para highlight
window.addEventListener('scroll', function() {
    // Atualiza item ativo no menu
    // Mostra/esconde botão "voltar ao topo"
});
```

### Cards Flip 3D
```css
.card-inner {
    transform-style: preserve-3d;
    transition: transform 0.8s;
}

.image-card:hover .card-inner {
    transform: rotateY(180deg);
}
```

## 📱 Responsividade

### Breakpoints
- **Desktop**: > 768px
- **Tablet**: 768px - 1024px  
- **Mobile**: < 768px

### Adaptações Mobile
- Menu reduzido
- Cards em coluna única
- Botões com tamanhos otimizados
- Tipografia ajustada

## 🎨 Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| Azul Principal | `#2E86AB` | Headers, menu, borders |
| Laranja Vibrante | `#F18F01` | Accents, hover states |
| Amarelo Suave | `#FFF8DC` | Backgrounds, cards |
| Gradiente | `#A23B72` | Background transitions |

## 🚀 Melhorias Futuras

- [ ] **Sistema de formulários** para contato
- [ ] **Galeria de fotos** expandida
- [ ] **Blog/Notícias** da escola
- [ ] **Área do aluno** com login
- [ ] **PWA** (Progressive Web App)
- [ ] **Otimização SEO** avançada
- [ ] **Testes automatizados**
- [ ] **CI/CD** com GitHub Actions

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👩‍💻 Autor

**Maristela Oliveira**
- GitHub: [@MARISTELAOLIVEIRA](https://github.com/MARISTELAOLIVEIRA)
- Email: [seu-email@example.com]

## 🙏 Agradecimentos

- **Unsplash** pelas imagens de alta qualidade
- **MDN Web Docs** pela documentação técnica
- **CSS-Tricks** pelas inspirações de design
- **GitHub** pela plataforma de hospedagem

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!

📝 **Última atualização**: Setembro 2025
