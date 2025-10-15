🧮 Calculadora Js
📘 Descrição do Projeto

Esta é uma calculadora web responsiva desenvolvida com HTML, CSS e JavaScript puro, projetada com um tema escuro (dark) em tons de azul e roxo, combinando design moderno, efeitos de brilho e gradientes suaves.

O objetivo é oferecer uma experiência agradável e fluida, com uma interface elegante e intuitiva para o usuário realizar cálculos básicos diretamente no navegador.

🎨 Características Visuais
Tema dark fixo, com gradiente azul–roxo.
Efeitos de hover e brilho suave nos botões.
Display translúcido com leve efeito “glass”.
Botões com sombras sutis e transições suaves.
Totalmente responsiva, adaptando-se a telas pequenas (celulares).

⚙️ Funcionalidades
Função	Descrição
C	Limpa todo o conteúdo da tela.
⌫ (Backspace)	Apaga apenas o último caractere digitado.
()	Permite agrupar expressões.
÷, ×, −, +	Operadores matemáticos básicos.
0–9 e .	Entrada de números e casas decimais.
=	Calcula o resultado da expressão digitada.
Teclado físico	Suporta teclas: números, operadores, Enter (igual), Backspace (apagar) e Esc (limpar).

🧩 Estrutura de Arquivos
calculadora-dark/
│
├── index.html → Estrutura principal e script interno
├── style.css  → Folha de estilos 
└── script.js  → Código JavaScript 

🧱 Tecnologias Utilizadas
Tecnologia	Finalidade
HTML5	Estrutura e elementos da página
CSS3	Estilização, gradientes e responsividade
JavaScript (ES6)	Lógica da calculadora e interação

🧠 Lógica JavaScript

A calculadora usa funções simples e diretas para manipular o valor do display:

function appendValue(value) {
  display.value += value; // adiciona caracteres ao display
}

function clearDisplay() {
  display.value = ''; // limpa tudo
}

function deleteLast() {
  display.value = display.value.slice(0, -1); // apaga o último caractere
}

function calculate() {
  try {
    display.value = eval(display.value.replace(/÷/g, '/').replace(/×/g, '*'));
  } catch {
    display.value = 'Erro'; // caso a expressão seja inválida
  }
}

O código também escuta eventos de teclado (keydown) para permitir digitação direta.

💻 Como Executar
Baixe ou copie o arquivo index.html.
Salve-o em uma pasta local.
Dê duplo clique no arquivo ou abra no navegador de sua preferência.
A calculadora estará pronta para uso.

📱 Responsividade
A interface se adapta automaticamente a telas menores.
Em telas pequenas, o tamanho dos botões e do display é reduzido.
A largura da calculadora se ajusta dinamicamente (máx. 90% da tela).

💡 Melhorias Futuras (opcionais)
Adicionar histórico de cálculos.
Implementar modo científico com funções como seno, cosseno e raiz.
Incluir animação neon pulsante em volta da calculadora.
Adicionar sons de clique nos botões.

👨‍💻 Autor
Davi Nascimento Pereira
Desenvolvedor Front-End
🔗 GitHub: https://github.com/DaviPereiraJs/Calculadora-Js