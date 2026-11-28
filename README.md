# MedMap

O MedMap é uma aplicação web de saúde preventiva. Muitas pessoas não sabem quais exames, consultas e vacinas precisam fazer, e o histórico de saúde da família costuma ficar só na memória. No MedMap, a pessoa cadastra o seu perfil, o histórico de saúde da família e os seus hábitos, e a aplicação mostra quais cuidados ela precisa e quando fazê-los.

**Disciplina:** ENG4021 - Projeto Integrado
**Instituição:** PUC-Rio
**Professor:** Alexandre Meslin
**Grupo:** Time 2 (turma 33B)

## Status do projeto

O MVP do MedMap está concluído. O Perfil de saúde, o Histórico familiar, o Check-up Inteligente, o calendário de cuidados e o gerenciamento da conta estão funcionando e integrados ao banco de dados.

## Sumário

- [Membros do grupo](#membros-do-grupo)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Protótipos](#protótipos)
- [Telas](#telas)
- [Fluxo de uso](#fluxo-de-uso)
- [Arquitetura do projeto](#arquitetura-do-projeto)
- [Como rodar o projeto](#como-rodar-o-projeto)
- [Exemplo de uso](#exemplo-de-uso)
- [Documentação adicional](#documentação-adicional)
- [Melhorias futuras](#melhorias-futuras)
- [Licença](#licença)

## Membros do grupo

| Nome | Função | GitHub |
| --- | --- | --- |
| Felipe Fraga | Desenvolvedor | [ffraga1](https://github.com/ffraga1) |
| Felipe Vasconcelos | Desenvolvedor | [felipeavasconcelos-blip](https://github.com/felipeavasconcelos-blip) |
| Gael Moraes | Desenvolvedor | [gaelmoraess](https://github.com/gaelmoraess) |
| Letícia Virgini | Desenvolvedora | [leticiavirgini-png](https://github.com/leticiavirgini-png) |
| Rafaela Ossaille | Desenvolvedora | [rafaelaossaille](https://github.com/rafaelaossaille) |
| Thiago Braz | Desenvolvedor | [thiagobraz524](https://github.com/thiagobraz524) |

## Funcionalidades

- Home e Como usar: apresentação do MedMap e explicação do seu funcionamento.
- Criar conta e Login: cadastro e acesso à conta com e-mail e senha.
- Página inicial: acesso ao Perfil de saúde, Histórico familiar, Check-up Inteligente e calendário de cuidados.
- Perfil de saúde: registro da data de nascimento, sexo e oito hábitos de saúde.
- Histórico familiar: registro de parentes, doenças e idade do diagnóstico, com opção de remover registros.
- Check-up Inteligente: recomendações personalizadas de exames, consultas, vacinas e hábitos, com opção de adicionar ao calendário.
- Calendário de cuidados: adicionar, concluir, reagendar e apagar cuidados preventivos.
- Minha conta: editar dados, trocar de conta, sair, excluir a conta, gerenciar o consentimento de dados, as preferências de notificação e avaliar o MedMap.

## Tecnologias

### Linguagens

- **HTML** e **CSS**: telas do site
- **Python**: back-end

### Frameworks e bibliotecas

- **Django**: back-end, rotas das telas e banco de dados

### Ferramentas

- **VS Code**: editor de código
- **Git** e **GitHub**: controle de versão
- **SQLite**: banco de dados do projeto (arquivo `db.sqlite3`)
- **Figma** e **Lovable**: design e protótipos
- **Kanban do Moodle**: organização das tarefas de cada sprint

## Protótipos

- [Design no Figma](https://www.figma.com/design/hC0vYHw3bqj2FYwUQB0ftd/Figma-time-2-ENG-4021?node-id=0-1&t=hGo2DWpb9pkVvA3d-1)
- [Protótipo no Figma](https://www.figma.com/make/p2kqCzxgwWj3IYYZ3roUE1/MedMap--atualizado-?t=l5wNJmRCFwn9r36C-1)
- [Protótipo no Lovable](https://lovable.dev/projects/603a8d27-59a2-4160-a01c-2c9390db849e)

## Telas

As telas ficam em `ArquivosDeCodigo/MeuSite/templates`, e os arquivos de estilo ficam em `ArquivosDeCodigo/MeuSite/static/css`.

### Home

![Home](Imagens/home.png)

Apresentação do MedMap e acesso às páginas públicas do site.

### Como usar

![Como usar](Imagens/como-usar.png)

Explicação dos quatro passos para utilizar o MedMap.

### Criar conta

![Criar conta](Imagens/criar-conta.png)

Formulário de cadastro de um novo usuário.

### Login

![Login](Imagens/login.png)

Acesso à conta por meio de e-mail e senha.

### Página inicial

![Página inicial](Imagens/pagina-inicial.png)

Acesso ao Perfil de saúde, Histórico familiar, Check-up Inteligente, calendário e próximos cuidados.

### Perfil de saúde

![Perfil de saúde](Imagens/perfil-saude.png)

Registro da data de nascimento, sexo e oito hábitos de saúde.

### Histórico familiar

![Histórico familiar](Imagens/historico-familiar.png)

Registro de doenças dos parentes, com 12 opções de doenças, idade do diagnóstico opcional e possibilidade de remover registros.

### Check-up Inteligente

![Check-up Inteligente](Imagens/checkup-inteligente.png)

Recomendações personalizadas de exames, consultas, vacinas e hábitos, com justificativas e opção de adicionar ao calendário. Caso o perfil esteja vazio, a tela apresenta um aviso.

### Calendário de cuidados

![Calendário de cuidados](Imagens/calendario-cuidados.png)

Calendário e lista de próximos cuidados, com opções de adicionar, concluir, reagendar e apagar cuidados.

### Minha conta

![Minha conta](Imagens/minha-conta.png)

Gerenciamento dos dados da conta, consentimento de dados, preferências de notificação e avaliação do MedMap.

## Fluxo de uso

1. Acesse a Home e conheça o MedMap.
2. Crie uma conta e faça login.
3. Na página inicial, acesse o card 01 - Perfil de saúde.
4. Preencha seus dados pessoais e hábitos de saúde.
5. Acesse o card 02 - Histórico familiar e registre as doenças dos seus parentes.
6. Acesse o card 03 - Check-up Inteligente e consulte suas recomendações personalizadas.
7. Adicione as recomendações desejadas ao calendário.
8. Acompanhe seus próximos cuidados na página inicial, podendo concluir, reagendar, adicionar ou apagar cuidados.

## Arquitetura do projeto

O MedMap utiliza Django para o funcionamento do site e SQLite para o armazenamento dos dados. As interfaces são desenvolvidas em HTML e CSS, e as funcionalidades são implementadas em Python.

### Estrutura de pastas

- `ArquivosDeCodigo/MeuSite/`: configurações e funcionalidades do site.
  - `settings.py`: configurações do projeto.
  - `views.py`: lógica das funcionalidades.
  - `urls.py`: rotas do site.
  - `templates/`: arquivos HTML das telas.
  - `templates/includes/`: componentes compartilhados, como a barra superior e o rodapé.
  - `static/`: arquivos estáticos do site.
  - `tests.py` e `test_*.py`: testes automatizados.
- `ArquivosDeCodigo/banco_de_dados/`: gerenciamento dos dados.
  - `models.py`: modelos do banco de dados.
  - `migrations/`: alterações na estrutura do banco de dados.
  - `tests.py` e `test_*.py`: testes automatizados.
- `ArquivosDeCodigo/manage.py`: gerenciamento do projeto Django.
- `ArquivosDeCodigo/db.sqlite3`: banco de dados SQLite.
- `ArquivosDeCodigo/popular_banco.py`: criação dos dados de exemplo.
- `ArquivosDeCodigo/requirements.txt`: dependências do projeto.
- `Documentos/`: documentação e atividades do projeto.
- `Imagens/`: capturas de tela utilizadas no README.
- `README.md`: documentação geral do projeto.

## Como rodar o projeto

### Executar pelo GitHub Codespaces

Abra o repositório no GitHub Codespaces e execute os seguintes comandos no terminal, a partir da raiz do repositório:

```bash
git pull
cd ArquivosDeCodigo
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Na aba Portas do Codespace, abra a porta 8000 para acessar o site.

### Conta de exemplo

Para acessar o MedMap com os dados de exemplo:

- E-mail: `ana@medmap.com`
- Senha: `MedMapDemo123!`

### Testes automatizados

Para executar os testes, rode o seguinte comando dentro da pasta `ArquivosDeCodigo`:

```bash
python manage.py test
```

### Dados de exemplo

Caso seja necessário recriar os dados de exemplo, execute dentro da pasta `ArquivosDeCodigo`:

```bash
python popular_banco.py
```

## Exemplo de uso

Maria cria uma conta no MedMap e preenche seu Perfil de saúde com seus dados pessoais e hábitos. Em seguida, registra as doenças de seus parentes no Histórico familiar.

No Check-up Inteligente, Maria consulta suas recomendações personalizadas e os motivos de cada cuidado. Ela adiciona as recomendações ao calendário e acompanha seus próximos cuidados na página inicial, podendo concluir, reagendar ou apagar cada cuidado.

## Documentação adicional

As recomendações do Check-up Inteligente são baseadas em diretrizes de saúde preventiva das seguintes instituições:

- Ministério da Saúde
- Instituto Nacional de Câncer (INCA)
- Sociedades médicas brasileiras
- U.S. Preventive Services Task Force (USPSTF)

As recomendações consideram a idade, o sexo, os hábitos de saúde e o histórico familiar de cada usuário.

- [Diretrizes e recomendações do Check-up Inteligente](Documentos/RecomendacoesCheckup.txt)
- [Documento do projeto (Google Docs)](https://docs.google.com/document/d/1XEaQMvfLpiWesibYZ-AwQ24oDW-SMko7l49yNKJLPTo/edit)
- [Modelagem de dados](https://docs.google.com/document/d/1XEaQMvfLpiWesibYZ-AwQ24oDW-SMko7l49yNKJLPTo/edit?tab=t.l9mjjwr8762q)
- Pasta `Documentos/`, com os links das atividades de cada sprint.

## Melhorias futuras

- Enviar lembretes por e-mail.
- Permitir mais de um perfil por conta, para acompanhar a saúde dos filhos ou dos pais.
- Exportar as recomendações do Check-up Inteligente em PDF.
- Publicar o MedMap em um servidor.

O projeto já aceita as variáveis de ambiente `MEDMAP_SECRET_KEY` e `MEDMAP_DEBUG` para auxiliar na configuração do ambiente de produção.

## Licença

Projeto acadêmico, sem licença definida.
