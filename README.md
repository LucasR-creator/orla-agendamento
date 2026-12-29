# Orla

Aplicativo de agendamento para Android, criado como projeto de portfólio para explorar interfaces nativas, persistência local e regras de disponibilidade. A demonstração usa uma barbearia como exemplo.

> **Estado do projeto** — protótipo local. Cliente e gestão compartilham dados no mesmo aparelho. Ainda não há sincronização entre dispositivos, WhatsApp ou atendimento com Ollama.

## Telas

| Agenda | Acesso do cliente |
|:---:|:---:|
| ![Agenda do Orla no Android](agenda.png) | ![Tela de login do Orla no Android](login.png) |

Capturas obtidas no emulador Android 15 durante os testes da versão 9.2.

## O que funciona

- Cadastro e acesso de clientes, com sessão local.
- Agenda por serviço, profissional, data e horário, com reserva de visitante.
- Consulta, remarcação e cancelamento de reservas na conta do cliente.
- Área de gestão para cadastrar o primeiro responsável, consultar a agenda e alterar dados da empresa, serviços e profissionais.
- Banco SQLite local com regra para bloquear horários sobrepostos para o mesmo profissional.

A senha é armazenada como resultado de PBKDF2 com sal aleatório. A sessão é encerrada após mais de cinco minutos em segundo plano. A primeira pessoa que configurar a gestão no aparelho será responsável pela área administrativa.

## Experimentar no Android

O protótipo exige Android 8 ou superior. O APK de desenvolvimento está em [Orla-9.2.apk](Orla-9.2.apk). Transfira o arquivo para o celular e abra-o para instalar. O Android pode solicitar permissão para instalar aplicativos dessa origem.

A instalação cria os ícones **Orla Cliente** e **Orla Gestão**. Na gestão, crie o primeiro acesso. Na área do cliente, escolha serviço, profissional, data e horário, e confirme a reserva. Use dados fictícios durante a avaliação.

Ao atualizar a versão 9, escolha **Atualizar**, sem desinstalar. Dados anteriores do WebView ficam em armazenamento separado e não são importados automaticamente. O acesso opcional à agenda antiga não foi validado com dados reais preenchidos.

## Como foi construído

O Android usa Java e componentes nativos. A interface e os fluxos estão em `android/MainActivity.java`. No arquivo [Orla-codigo-fonte.zip](Orla-codigo-fonte.zip), `android/Store.java` cria o banco SQLite e suas regras de conflito de horário. A tela da gestão utiliza a mesma instalação e o mesmo banco da área do cliente.

O código inclui também uma interface web e uma implementação para Windows com WebView2, mantidas separadas do aplicativo nativo. Seus dados não são compartilhados com o Android. **Os executáveis Windows não foram testados em um computador Windows real nesta entrega.**

## Testes realizados

Em 29 de dezembro de 2026, a versão 9.2 foi instalada como atualização da 9.0 em um emulador Android 15. Foram verificados abertura das duas áreas, cadastro, login, criação de reserva, consulta na conta do cliente, configuração da gestão e visualização da reserva pela empresa. Não houve teste em telefone físico.

A regra SQLite foi testada em banco temporário para conflitos parciais, horários adjacentes, profissionais diferentes, cancelamento e remarcação. Execute o teste com:

```bash
python3 qa/store_test.py
```

Os registros e as capturas estão na pasta `qa/android15` dentro do arquivo de código-fonte. As instruções de compilação e instrumentação estão em [BUILD.md](BUILD.md).

## Limitações e próximos passos

- Os dados ficam no aparelho. Desinstalar ou apagar os dados pode remover a agenda. Não há backup automático nem recuperação de senha por e-mail.
- Login e armazenamento local atendem à demonstração. Para uso real, seriam necessários servidor, autenticação e banco compartilhado, além de revisão de segurança e privacidade.
- Integração com WhatsApp, lembretes e Ollama não está ativa nesta versão.
- A versão para Windows precisa de validação em um computador real. O aplicativo Android precisa de testes em aparelhos e versões adicionais.

O projeto foi desenvolvido com apoio de ferramentas de inteligência artificial e revisões guiadas por testes.
