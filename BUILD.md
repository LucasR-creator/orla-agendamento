# Compilação a partir do código-fonte

A partir da raiz do projeto, execute python3 bundle.py. O processo incorpora ui/style.css e ui/app.js em Orla.html sem CDN.

## Testes da interface web

No Linux com Node 24, instale as dependências com npm ci e execute npm test. Os dois testes usam um perfil temporário do Chromium. qa/booking.cjs testa reserva, troca de horário, cancelamento e edição da empresa. qa/check.cjs testa login, isolamento na interface e concorrência no IndexedDB. Esses testes cobrem a interface web, separada da interface nativa do Android.

## Android

O script android/build.sh usa Java, o compilador Eclipse ECJ 3.38, Android Platform 35, Build Tools 35 e zip. Defina BT com a pasta dos Build Tools, PLATFORM com o android.jar e ECJ com o arquivo do compilador. Defina KEYSTORE com seu keystore PKCS12 protegido, de alias orla, e ORLA_PASS com a senha de assinatura no ambiente de build. Rode bash android/build.sh. Preserve sua chave e nunca a inclua no repositório. O APK de teste fornecido usa assinatura de desenvolvimento. Uma assinatura diferente pode exigir reinstalação e resultar na perda de dados locais.

## Windows x64

Use Python com ziglang 0.13.0 e o pacote Microsoft.Web.WebView2 1.0.2903.40 do NuGet extraído em uma pasta separada. Em Linux, defina PY com o caminho do Python desse ambiente e WV com a pasta que contém build/native e LICENSE.txt do NuGet. Rode bash windows/build.sh e distribua a pasta Orla-Windows completa. O WebView2 carrega a página por mapeamento de uma pasta local, com o mesmo perfil para os dois executáveis. O domínio reservado orla.invalid é interno à janela, sem conexão a um servidor.


## Teste de abertura no Android

Use um emulador descartável com o sistema já inicializado. Com a versão 9 instalada no emulador, o teste de início instala a versão 9.2 sobre a anterior, encerra o processo antes de cada abertura e procura o sinal de que a tela ficou pronta. Use a instrumentação apenas em uma instalação de teste vazia. Ela grava contas e uma reserva fictícia. Não execute no seu aparelho de uso diário. Para essa fase, use a mesma chave de desenvolvimento no APK principal e no APK de teste. O pacote de teste não faz parte da distribuição do aplicativo.

~~~bash
bash qa/android-startup.sh Orla-9.2.apk
bash qa/instrument/build.sh
adb install -r qa/instrument/Test.apk
adb shell am instrument -w br.com.orla.localcheck/.Verify
adb uninstall br.com.orla.localcheck
~~~

## Códigos de diagnóstico

A abertura do banco ou da tela inicial pode indicar ORLA-11. Nesse caso confira o espaço livre e toque em tentar novamente. ORLA-12 identifica uma operação que não foi concluída e ORLA-13 identifica uma falha ao acessar a conta. Não limpe os dados do aplicativo para tentar corrigir uma falha.

Os códigos ORLA-01 a ORLA-06 correspondem apenas ao modo anterior do WebView. O banco orla-nativa.db é independente do IndexedDB legado.

## Verificação do SQLite

Execute `python3 qa/store_test.py` na raiz. O script testa a definição SQL do Android num banco temporário em memória. Inclui conflitos em intervalos parciais, horários adjacentes, uso simultâneo de profissionais diferentes, cancelamento e remarcação.
