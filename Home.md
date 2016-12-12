// PROGRAMA CRIADO POR ESTEVÃO PLIS..EM ^^

Program Pzim ;
Uses crt;

// --------------------
//----------------------------------------------------------------------------------------------------------//
   
//Variaveis da Autenticaçao
var
PIN:integer; // Padrão  >> 2016  <<
op:integer;  // OF AINDA     
login:string;	// Padrão >> estevao <<	
tete:integer;	

//Variaveis HORA E DATA
Var 
Dia, Mes, Ano, Dia_Semana, Hora, Minuto, Segundo, Dec_Segundo : Word;
        
//Variaveis da Media 
var  
nota1:integer;
nota2:integer;
media:integer;
media2:real;
qaluno:integer;

//Variavel 
var
sair:char;

// EFEITO 

procedure efeito;
begin 
textcolor (12);
writeln('');
writeln('---------------------------------------------');
writeln('Verificando Login.....');
delay(1000);
writeln('Verificando Pin..............');
delay(2000);
writeln('Conectando ao Banco de dados...................');
delay(2000);
writeln('Conectado');
delay(4000);
clrscr;
end;

// RETORNA NO MENU CASO DIGITE  [ S ] PARA SAIR 

procedure menu;
begin
clrscr;
writeln('');
textcolor(14);
writeln('Logado com sucesso ','>>''',login);
writeln(''); 
textcolor(10);
writeln(' || [ 1 ] - CALC.MEDIA /// [ 2 ] - CRYPT.MENSAGEM /// [ 3 ] - SAIR || ');
writeln('');
writeln(' || [ 4 ] - GERAR ARQUIVO .BIN /// [ 5 ] - ABRIR ARQUIVO .BIN || ');
writeln('');
writeln(' || [ 6 ] - PDV PIZZARIA /// [ 7 ] - NADA || ');
writeln('');
write('>> ');
op :=0;
read(op);
clrscr;
                      

end ;     


//----------------------------------------------------------------------------------------------------------//

//Inicio do Programa   
Begin


writeln('--------------------------------------------------------------------------------');
writeln('--------------------------------------------------------------------------------');
writeln('');
writeln('                               Azimuvi v.1.0.1');
writeln('                      Contato :> estevaorssouza@gmail.cnom');
writeln('');
writeln('--------------------------------------------------------------------------------');
writeln('--------------------------------------------------------------------------------');
writeln('');

// --------
textcolor (14);
write('Login >> ');
read(login);
textcolor (14);
write('Pin >> ');
read(pin);
textcolor (9);
//Condicional e checando e validando o login e senha e logo abaixo vou tentas cria uma validaçao por um arquivo gerado na pasta chamado .dll ou . data  ou uma autent .bin '- qem sabe né hehe
if ( login = 'estevao' ) and ( pin = 2016 ) then
begin

//Efeito da  procedure '-
efeito;
  
//Conectado

writeln('');
textcolor(14);
writeln('Logado com sucesso ','>>''',login);
writeln(''); 
GetDate(Ano, Mes, Dia, Dia_Semana);
GetTime(Hora, Minuto, Segundo, Dec_Segundo);
Writeln('Sao ', Hora, 'h', Minuto, 'm', Segundo,'s'); 
Writeln(Dia, ' de ', Mes, ' de ', Ano);
writeln('');
textcolor(10);
writeln(' || [ 1 ] - CALC.MEDIA /// [ 2 ] - CRYPT.MENSAGEM /// [ 3 ] - SAIR || ');
writeln('');
writeln(' || [ 4 ] - GERAR ARQUIVO .BIN /// [ 5 ] - ABRIR ARQUIVO .BIN || ');
writeln('');
writeln(' || [ 6 ] - PDV PIZZARIA /// [ 7 ] - NADA || ');
writeln('');
write('>> ');
op :=0;
read(op);
clrscr;
end ;

// ERRO A SENHA


//Condicional para AS OPÇOES LOGO ACIMA

/// OPÇÃO 1 MEDIA DE ALUNOS 

if op = 1 then
begin
writeln('');
writeln('Digite a Nota do Aluno >>> ');
read(nota1);
writeln('Digite a Nota do Aluno >>> ');
read(nota2);
media:=nota1+nota2;
media2:=media/2; 
writeln('Nota Do Aluno e ','',media2);
writeln('');
write('Deseja Voltar ao menu [ s ] >>> ');
read(sair);   
end;

//RETORNA MENU
if sair = 's' then
menu;

// --------------------------------------------------------

// OPÇÃO 2 SOMA
if op = 2 then
begin
writeln('Em contrucao');
delay(1000);
writeln('');
write('Deseja Voltar ao menu [ s ]  >>> ');
read(sair);
end;

// RETORNA MENU
if ( sair = 's' ) or ( sair = 'S' ) then
menu;

// --------------------------------------------------------

// OPÇÃO 3 SOMA
if op = 3 then
begin
writeln('Em contrucao');
delay(1000);
writeln('');
write('Deseja Voltar ao menu [ s ]  >>> ');
read(sair);
end;

// RETORNA MENU
if ( sair = 's' ) or ( sair = 'S' ) then
menu;

// --------------------------------------------------------

// OPÇÃO 4 SOMA
if op = 4 then
begin
writeln('Em contrucao');
delay(1000);
writeln('');
write('Deseja Voltar ao menu [ s ]  >>> ');
read(sair);
end;

// RETORNA MENU
if ( sair = 's' ) or ( sair = 'S' ) then
menu;

// --------------------------------------------------------

// OPÇÃO 5 SOMA
if op = 5 then
begin
writeln('Em contrucao');
delay(1000);
writeln('');
write('Deseja Voltar ao menu [ s ]  >>> ');
read(sair);
end;

// RETORNA MENU
if ( sair = 's' ) or ( sair = 'S' ) then
menu;
 
//Caso erre o Login
		
End.