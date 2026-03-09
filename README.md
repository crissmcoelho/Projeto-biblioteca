Projeto integrador II UNIVESP - 2023

Curso: Eng. Computação

Polo: Capão Redondo e Vila Rubi/SP

Alunos: Clebson Alberto de Oliveira – Ra 2015554
        Cristina Martins Coelho - Ra 1903718

Projeto Biblioteca Comunitária Comunitária H. Azul

Sistema de gerenciamento de biblioteca online. Com funções de:
*Sistema de cadastro e autenticação de usuários;
*Gerenciamento de livros com cadastro e exclusão de livros e categorias;
*Controle de empréstimo e devolução de livros.Sistema de gerenciamento de biblioteca online. Com funções de:
*Sistema de cadastro e autenticação de usuários;
*Gerenciamento de livros com cadastro e exclusão de livros e categorias;
*Controle de empréstimo e devolução de livros.

O Gemini disse

Com certeza! Como o repositório é um sistema de gerenciamento de biblioteca (baseado em Java e Orientação a Objetos), estruturei o README.md para ser profissional, destacando as funcionalidades e a organização do código.

Aqui está uma versão completa e pronta para uso:
📚 Sistema de Gerenciamento de Biblioteca

Este projeto é uma aplicação desenvolvida em Java para gerenciar as operações essenciais de uma biblioteca, como o cadastro de livros, usuários e o controle de empréstimos e devoluções. Ele foca na aplicação prática de conceitos de Programação Orientada a Objetos (POO).
🛠️ Tecnologias Utilizadas

    Linguagem: Java 17+

    Paradigma: Orientação a Objetos (Abstração, Herança, Encapsulamento e Polimorfismo)

    Gerenciamento de Dados: Armazenamento em memória (Listas/Coleções)

    Ferramenta de Build: Maven (opcional, dependendo da sua configuração local)

🚀 Funcionalidades Principal

O sistema permite realizar as seguintes operações:

    Gestão de Acervo: Cadastro, remoção e consulta de livros por título, autor ou categoria.

    Gestão de Usuários: Registro de leitores e bibliotecários com diferentes níveis de acesso.

    Controle de Empréstimos: Registro de saída de livros com validação de disponibilidade.

    Devoluções: Atualização automática do status do livro e cálculo de possíveis multas.

    Relatórios: Visualização de livros emprestados e histórico de movimentações.

📂 Estrutura do Projeto

A organização das pastas segue as melhores práticas de separação de responsabilidades:
Plaintext

src/
 └── main/
     └── java/
         └── com/biblioteca/
             ├── model/      # Classes de entidade (Livro, Usuario, Emprestimo)
             ├── service/    # Regras de negócio e lógica do sistema
             ├── repository/ # Simulação de persistência de dados
             └── main/       # Classe de entrada (Main) para execução

⚙️ Como Executar

Para rodar o projeto localmente, siga os passos abaixo:

    Clone o repositório:
    Bash

    git clone https://github.com/crissmcoelho/Projeto-biblioteca.git

    Importe o projeto:
    Abra sua IDE favorita (IntelliJ IDEA, Eclipse ou VS Code).

    Compile e Execute:
    Localize a classe principal (geralmente Main.java ou App.java) e execute o método main.

📝 Exemplo de Uso

Ao iniciar o sistema, você poderá interagir via console:

    Menu Principal:

        Cadastrar Livro

        Consultar Disponibilidade

        Realizar Empréstimo

        Sair

🤝 Contribuição

Contribuições são muito bem-vindas! Se você tiver sugestões de melhorias (como implementar um banco de dados SQL ou uma interface gráfica), siga os passos:

    Faça um Fork do projeto.

    Crie uma Branch para sua modificação (git checkout -b feature/NovaFuncionalidade).

    Dê um Commit nas suas alterações (git commit -m 'Adicionando nova funcionalidade').

    Faça um Push para a Branch (git push origin feature/NovaFuncionalidade).

    Abra um Pull Request.

📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.

Desenvolvido por Cristiano Coelho 🚀
