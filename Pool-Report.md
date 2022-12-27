1. Abrindo o Pool Report por dentro do B1;

2. Indo em "Templates Administrar"

![image](https://user-images.githubusercontent.com/93150624/209695540-7e341110-bcb5-42b5-a411-75ee8a92197d.png)

3. Tela de "Template Administração"

![image](https://user-images.githubusercontent.com/93150624/209695636-0d69a3ee-8577-4023-8e90-94f56652a162.png)

   3.1 Template de Corte --> Para que o usuário tivesse em tela, a informação de corte, mais um campo foi criado, o "Tamanho do corte (mm)":

   ![image](https://user-images.githubusercontent.com/93150624/209696887-98896ea1-ac74-417b-ba46-c3b1917aa6d8.png)

   3.2 Indo até o campo, foi desenvolvido a seguinte query: 
```
   SUBSTR_REGEXPR( '(.+?)\.' IN BEAS_FTPOS."ItemCode" OCCURRENCE 4 GROUP 1)
```   
   Essa query nasceu do HANA a partir da seguinte query: 

   ```
SELECT 
       SUBSTR_REGEXPR( '(.+?)\.' IN "ItemCode" OCCURRENCE 4 GROUP 1)
   FROM OITM
```

   3.2 Template de Anodização --> Para que o usuário tivesse em tela uma coluna contendo as informação da micragem (classe), foi criado o campo 
   "Micragem", e dentro dele, a seguinte query:

```
SUBSTR_REGEXPR( '(.+?)\.' IN BEAS_FTPOS."ItemCode"||'.' OCCURRENCE 6 GROUP 1)
```
   Essa query possui a mesma origem, do HANA.

   Além das informações do campo, foi preciso alterar o "Filtro" da aba "Ordenar sequência e Filtro"
   Antes:
```
BEAS_FTHAUPT.TYP IN ('MTO', 'INDUSTRIALIZACAO') AND BEAS_FTHAUPT.APSSTATUS = 1
```   

   Depois:
```
BEAS_FTHAUPT.TYP IN ('MTO', 'INDUSTRIALIZACAO') AND BEAS_FTAPL.AG_ID IN ('ANODIZAR') AND BEAS_FTHAUPT.APSSTATUS = 1
```

Nota-se que anteriormente, apenas a informação da BEAS_FTHAUPT, com os conteúdos de itens "MTO" e de "INDUSTRIALIZAÇÃO" eram necessários, além de seus status ser 1. O status 1 significa que a OP está planificada.

Após as alterações, onde busca-se apenas itens anodizados em OP's, adicionamos o BEAS_FTAPL, com o AG_ID buscando 'ANODIZAR', e com o status de 1.

