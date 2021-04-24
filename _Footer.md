1. )No VS Code inserir montagem da variável com a lista  SXG.
		If  ! Empty(X3_GRPSXG) .And.(X3_GRPSXG + ";", cSXG) == 0 .And. X3_PROPRI = "U"
			cSXG += X3_GRPSXG + ";"
		endif
		cX3_RESERV:=""
		cX3_OBRIGAT:= ""
		cX3_USADO:=  "x       x       x       x       x       x       x       x       x"+;
						"       x       x       x       x       x       x       "
        If ! "_FILIAL" $ Upper(SX3->X3_CAMPO)
			cX3_RESERV:= "     xx "
			cX3_OBRIGAT:=" "
			cX3_USADO:= "x       x       x       x       x       x       x       x"+;
			      		" x       x       x       x       x       x       x xx     "	
		EndIf.
2. )Criar um SX3 passar por parâmetro a string "sx3".
3. )Abrir pelo Protheu1 no APSDU os arquivos sx1.dbf, sx2.dbf, sx3.dbf, sx4.dbf, sx6.dbf, sx7.dbf, sx8.dbf, sx9.dbf, sxa.dbf, sxb.dbf, six.dbf.
4. ) Após abrir o arquivo ir no APSDU e copiar os arquivos na pasta SX e alterar para CTREE. 