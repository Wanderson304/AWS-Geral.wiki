**Amazon EC2**

Capacidade computacional segura e redimensionável na nuvem. Lance aplicativos quando necessário, sem compromissos antecipados.

[Doc EC2 Windows](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/WindowsGuide/concepts.html) <br>
[Solução de Problemas EC2 Windows](https://docs.aws.amazon.com/pt_br/AWSEC2/latest/WindowsGuide/troubleshooting-windows-instances.html) <br>

**Outros**

[EC2 básico](https://www.youtube.com/watch?v=BRjOONFD9A0&list=PLMpVQWIR2lKesl8rRdVg4qbQcP64xGI2z&index=6) - 10:00<br>
[C2 avançado - ELB](https://www.youtube.com/watch?v=KtaUy2w9TOA&list=PLMpVQWIR2lKesl8rRdVg4qbQcP64xGI2z&index=8) <br>
[EP 08 - AWS EC2 - Como criar, gerenciar e otimizar máquinas virtuais na Amazon usando AWS EC2](https://www.youtube.com/watch?v=APQtle-PkHE) <br>
[What is EC2 Userdata | Public-Private IP | AMI | Placement Groups | Install Nginx/Apache EC2](https://www.youtube.com/watch?v=s3G4p0CLG20) <br>
[Como criar um servidor VPS gratuito (AWS - EC2 Instance)](https://www.youtube.com/watch?v=z0gbInwbf8c) <br>
[Aula Pratica AWS Systems Manager - Executando comandos Remotos nos servidores EC2](https://www.youtube.com/watch?v=VBkY5wE40IE) <br>
[Automação de E_mail](https://www.youtube.com/watch?v=6WH9fTQ82mo) <br>
[How to create an Amazon AWS Linux EC2 Instance | For The Beginne](https://www.youtube.com/watch?v=tu6OykN9fh8) - OK <br>
[Amazon EC2 Masterclass](https://www.youtube.com/watch?v=jLVPqoV4YjU) <br>
[EC2 Launch Template - Part 17](https://www.youtube.com/watch?v=94b-SD2K8qk) <br>

**Tutorias de desligamento**

[Ligando e Desligando Instancias EC2 com Python | Robert Silva](https://www.youtube.com/watch?v=JDBOonyPSkQ) <br>
[Como ligar e desligar instâncias EC2 na AWS Usando Lambda e Eventbridge](https://www.youtube.com/watch?v=9ac8bCPHPlQ) <br>

https://aws.amazon.com/pt/blogs/apn-latam/automatizando-o-startstop-das-suas-instancias-ec2/

https://docs.aws.amazon.com/pt_br/lambda/latest/dg/services-cloudwatchevents-expressions.html

https://www.freeformatter.com/cron-expression-generator-quartz.html

https://cleitonbueno.com/linux-crontab/

http://www.cronmaker.com/;jsessionid=node01hvmi8p03wbx4103dslrcw2hyb319710.node0?0

https://www.youtube.com/watch?v=EI9mTrEBOJw

https://www.youtube.com/watch?v=instSVC6gk0

https://www.ibm.com/support/knowledgecenter/pt-br/SS4GCC_6.1.0/com.ibm.urelease.doc/topics/r_cronexpressions.html

https://www.youtube.com/watch?v=8gfSS-ZIulQ

https://www.lazarete.com.br/posts/start-e-stop-de-inst%C3%A2ncia-ec2-aws-autom%C3%A1tico-utilizando-os-servi%C3%A7os-lambda-e-cloudwatch/ (Bom)

[AWS Instance Scheduler (Start/Stop EC2 & RDS instances automatically) - Full Real-time Demo.](https://www.youtube.com/watch?v=6d9gBn2Xv8s) - [[TOP]]<br> 
[How to Automatically Stop/Start EC2 instances using AWS Lambda| Cloudwatch Events Scheduler](https://www.youtube.com/watch?v=instSVC6gk0) - [[TOP]] <br> 

**Comandos do Dia a Dia**

**Configurando uma instância Windows**

**Obs:**<br>

         Os comandos a seguir devem ser executados no Prompt de Comando da instância.<br>
         Os traços (--) não faz parte dos comandos

**Definindo um horário da instância**

**Alteração do fuso horário**

Exibir uma lista de horários <br>
-- tzutil /l. [Pressione Enter]<br>

Atribuir o fuso horário a uma instância <br>
-- tzutil /s "Nome do fuso horário" [Pressione Enter] <br>

**Configuração de Network Time Protocol (NTP)**

Verificar a configuração de NTP<br>

Obtenha a configuração de NTP atual digitando o seguinte comando<br>
-- w32tm /query /configuration

Obtenha o status da configuração atual digitando o seguinte comando<br>
-- w32tm /query /status

**Alterar o servidor NTP para usar o Amazon Time Sync Service**

Na janela de prompt de comando, execute o seguinte comando<br>
-- w32tm /config /manualpeerlist:169.254.169.123 /syncfromflags:manual /update

Verifique suas novas configurações usando o seguinte comando<br>
-- w32tm /query /configuration <br>

**Alterar os servidores NTP**

Na janela de prompt de comando, execute o seguinte comando<br>
-- w32tm /config /manualpeerlist:comma-delimited list of NTP servers /syncfromflags:manual /update <br>

Em que a lista separada por vírgulas de servidores NTP é a lista de servidores NTP que a instância usará. 

Verificar as novas configurações usando o seguinte comando<br>
-- w32tm /query /configuration