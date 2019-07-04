**Ferramenta de Linha de comando para gerenciamento de serviço da AWS.**


**Comandos AWS CLI para AWS RDS**<br>
  
      Os comandos abaixo devem ser executados dentro do console AWS CLI. 
      É necessário está conectado ao grupo de recursos do AWS RDS com acesso master.
      Para comandos com mais de uma linhas use o \, para pular uma linha.

      Observações:

      Os parâmetros dentro de colchetes [Exemplo] devem ser substituídos pelos<br>
      parâmetros de sua instância. 

      Exemplo: comando linha1 \
                      --Linha3 \
                      --linha3

Site interessantes

[Gerenciando serviços amazon com Shell](http://www.matera.com/blog/post/gerenciando-seus-servicos-aws-via-shell-script)<br>

Para Linux<br>
 [Criar uma instância de banco de dados MySQL usando a AWS CLI](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_CreateInstance.html)<br>

 aws rds create-db-instance \
    --db-instance-identifier [mydbinstance] \
    --db-instance-class [db.m1.small] \
    --engine [MySQL] \
    --allocated-storage [20] \
    --master-username [masterawsuser] \
    --master-user-password [masteruserpassword] \
    --backup-retention-period [3]

Para Linux<br>
[Atualizar um DB snapshot para uma nova versão do mecanismo de banco de dados, use o comando modify-db-snapshot da AWS](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_UpgradeDBSnapshot.MySQL.html) CLI.<br>

aws rds modify-db-snapshot \
    --db-snapshot-identifier [mydbsnapshot] \
    --engine-version [new_version]

Para Linux<br>
[Reinicializar uma instância de banco de dados usando a AWS CLI, chame o comando reboot-db-instance](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_RebootInstance.html)<br>

aws rds reboot-db-instance \
    --db-instance-identifier [mydbinstance]

Para Linux<br>
[Interromper uma instância de banco de dados usando a AWS CLI, chame o comando stop-db-instance com os seguintes parâmetros:](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_StopInstance.html)<br>

stop-db-instance --db-instance-identifier [mydbinstance]

Para Linux<br>
[Iniciar uma instância de banco de dados usando a AWS CLI, chame o comando start-db-instance com os seguintes parâmetros:](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_StartInstance.html)<br>

start-db-instance --db-instance-identifier [mydbinstance]

Para Linux<br>
[Excluir uma instância de banco de dados usando a AWS CLI, chame o comando delete-db-instance com as seguintes opções:](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)<br>

aws rds delete-db-instance \
    --db-instance-identifier [mydbinstance]  \
    --final-db-snapshot-identifier [mydbinstancefinalsnapshot] \
    --delete-automated-backups 

Para Linux<br>
[Usando tags. É possível adicionar, listar ou remover tags para uma instância de banco de dados usando a API Amazon RDS.](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_Tagging.html
)
 
Para adicionar uma ou mais tags a um recurso do Amazon RDS, use o comando [add-tags-to-resource](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_Tagging.html) da AWS CLI.<br>
Para listar as tags em um recurso do Amazon RDS, use o comando [list-tags-for-resource](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_Tagging.html) da AWS CLI.<br>
Para remover uma ou mais tags de um recurso do Amazon RDS, use o comando [remove-tags-from-resource](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_Tagging.html) da AWS CLI.<br>

Para Linux<br>
[criar uma réplica de leitura de uma instância de banco de dados de origem do MySQL, MariaDB, Oracle ou PostgreSQL, use o comando create-db-instance-read-replica da AWS CLI.](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)<br>

aws rds create-db-instance-read-replica \
    --db-instance-identifier [myreadreplica] \
    --source-db-instance-identifier [mydbinstance]

Para Linux<br>
[criar uma réplica de leitura de uma instância de banco de dados de origem do MySQL, MariaDB, Oracle ou PostgreSQL, use o comando create-db-instance-read-replica da AWS CLI](https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)

aws rds create-db-instance-read-replica \
    --db-instance-identifier [myreadreplica] \
    --source-db-instance-identifier [mydbinstance]
