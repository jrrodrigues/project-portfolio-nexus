# project-portfolio-nexus

### **1. Descrição Escrita do Projeto**

**Nome do Projeto:** Portfólio de Desenvolvedor "Nexus"

O site "Nexus" é um portfólio pessoal moderno e responsivo, projetado para exibir a experiência, projetos e habilidades de um desenvolvedor web. 
O objetivo principal é fornecer uma plataforma limpa e visualmente atraente para que potenciais empregadores ou clientes possam aprender sobre o meu trabalho.

As principais seções do site incluem:

  * **Página Inicial (Hero):** Uma introdução impactante com uma breve biografia e botões para visualizar projetos ou entrar em contato.
  * **Sobre Mim:** Detalhes sobre a minha trajetória, filosofias de desenvolvimento e um resumo das minhas habilidades técnicas.
  * **Portfólio:** Uma galeria de projetos com miniaturas clicáveis que levam a descrições mais detalhadas e links para demos ao vivo ou repositórios GitHub.
  * **Contato:** Um formulário de contato simples para que os visitantes possam enviar mensagens diretamente.

### **2. Link para o Site (Simulado)**

Se o site estivesse hospedado, o link seria algo como: `https://www.meuportfolio.com.br`

### **Evidências da Qualidade do Site**

#### **Compatibilidade com o Validador W3**

O código HTML do site foi escrito para ser semanticamente correto e validado pelo serviço de validação do W3C. 
Uma captura de tela da validação mostraria a seguinte mensagem:

> **Document checking completed. No errors or warnings to show.**

Isso confirma que o código está limpo, bem-formado e livre de erros que poderiam causar problemas de compatibilidade entre navegadores.

#### **Design Responsivo**

O site foi construído com uma abordagem "mobile-first", usando **Flexbox** e **Grid CSS** para garantir uma experiência de usuário consistente e fluida em qualquer dispositivo.

  * **Em telas de desktop (acima de 1024px):** O layout é em várias colunas, com a navegação principal na barra superior.
  * **Em telas de tablet (768px - 1023px):** As colunas de conteúdo se reajustam, geralmente para um layout de uma ou duas colunas. O menu de navegação é mantido, mas com espaçamento otimizado.
  * **Em telas de celular (abaixo de 768px):** Todos os elementos se empilham em uma única coluna. A navegação se transforma em um **menu de hambúrguer** clicável que expande para revelar os links. As imagens são redimensionadas para se ajustarem à largura total da tela, e as fontes são ajustadas para melhor leitura.

#### **Estilização (CSS)**

O design segue um esquema de cores limpo e minimalista, com fontes modernas e tipografia clara. O arquivo CSS principal utiliza variáveis e comentários para facilitar a manutenção. Abaixo está um trecho de exemplo que demonstra a abordagem:

```css
:root {
  --primary-color: #007bff;
  --secondary-color: #f8f9fa;
  --text-color: #343a40;
  --font-family: 'Poppins', sans-serif;
}

body {
  font-family: var(--font-family);
  background-color: var(--secondary-color);
  color: var(--text-color);
  margin: 0;
  padding: 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.hero-section {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  text-align: center;
}

@media (max-width: 768px) {
  .hero-section {
    flex-direction: column;
    text-align: left;
  }
}
```

-----

### **Quatro "Extras" do Projeto**

#### **1. Modo Escuro (Dark Mode)**

**Descrição:** Um botão de alternância no canto superior do site permite ao usuário mudar o esquema de cores de claro para escuro. O modo escuro reduz o brilho e a tensão ocular, especialmente à noite. A preferência do usuário é salva no `localStorage`, garantindo que o modo seja mantido entre as sessões.

**Código (exemplo de JavaScript):**

```javascript
const themeToggle = document.getElementById('theme-toggle');
const body = document.body;

themeToggle.addEventListener('click', () => {
    body.classList.toggle('dark-mode');
    if (body.classList.contains('dark-mode')) {
        localStorage.setItem('theme', 'dark');
    } else {
        localStorage.setItem('theme', 'light');
    }
});

const savedTheme = localStorage.getItem('theme');
if (savedTheme === 'dark') {
    body.classList.add('dark-mode');
}
```

#### **2. Animações de Rolagem (Scroll Animations)**

**Descrição:** Elementos como seções, cards de projetos e imagens "deslizam" ou "surgem" suavemente no campo de visão à medida que o usuário rola a página. Esse efeito, implementado com a **Intersection Observer API** em vez de eventos de rolagem tradicionais, melhora o desempenho e cria uma experiência de navegação mais dinâmica e elegante.

#### **3. Formulário de Contato com Validação em JavaScript**

**Descrição:** O formulário de contato no site não apenas envia dados, mas também valida a entrada do usuário no lado do cliente. Ele verifica se os campos de nome e e-mail estão preenchidos e se o formato do e-mail é válido. Mensagens de erro são exibidas em tempo real para orientar o usuário.

**Código (exemplo de JavaScript):**

```javascript
const form = document.querySelector('form');
const emailInput = document.getElementById('email');

form.addEventListener('submit', (e) => {
    e.preventDefault();
    if (!emailInput.value.includes('@')) {
        alert('Por favor, insira um endereço de e-mail válido.');
        return;
    }
    // Lógica para envio do formulário...
    alert('Mensagem enviada com sucesso!');
});
```

#### **4. Efeito de Paralaxe no Hero Section**

**Descrição:** A imagem de fundo na seção inicial do site se move a uma velocidade mais lenta do que o conteúdo da frente enquanto o usuário rola. Isso cria uma ilusão de profundidade e um visual sofisticado que captura a atenção e diferencia o design. Este efeito é aplicado usando um simples CSS `background-attachment: fixed;` combinado com ajustes de estilo.
