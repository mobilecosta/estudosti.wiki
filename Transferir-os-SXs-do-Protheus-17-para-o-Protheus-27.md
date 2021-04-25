1)No VS Code inserir montagem da variável com a lista SXG. I
f ! Empty(X3_GRPSXG) .And.(X3_GRPSXG + ";", cSXG) == 0 .And. X3_PROPRI = "U" cSXG += X3_GRPSXG + ";" endif cX3_RESERV:="" cX3_OBRIGAT:= "" cX3_USADO:= "x x x x x x x x x"+; " x x x x x x " If ! "_FILIAL" $ Upper(SX3->X3_CAMPO) cX3_RESERV:= " xx " cX3_OBRIGAT:=" " cX3_USADO:= "x x x x x x x x"+; " x x x x x x x xx " EndIf.
2)Criar um SX3 passar por parâmetro a string "sx3".
3)Abrir o Protheu17 na pasta data e criar uma pasta SX.
4 No APSDU os arquivos sx1.dbf, sx2.dbf, sx3.dbf, sx4.dbf, sx6.dbf, sx7.dbf, sx8.dbf, sx9.dbf, sxa.dbf, sxb.dbf, six.dbf.
5) Após abrir o arquivo ir no APSDU e copiar para a pasta SX e alterar para CTREE.
6)Na pasta data SX que está na 17 copiar todos os arquivos para uma pasta na 27 SX que está no protheus_data