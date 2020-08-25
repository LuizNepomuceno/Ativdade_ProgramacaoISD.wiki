def imc(altura, peso):
	'''
	#Para Calcular o IMC
  	'''
	return peso / altura**2


peso = float(input('Digite seu Peso (Kg): '))
altura = float(input('Digite sua Altura (m): '))

indice = imc(altura, peso)

print('Seu IMC é: {:.2f}'.format(indice))

### _if indice  < 17:_
###     _print('Muito abaixo do peso')_
### _elif indice  < 18.5:_
###     _print('Abaixo do peso')_
### _elif indice  < 25:_
###     _print('Peso Normal')_
### _elif indice < 30:_
###     _print('Acima do peso')_
### _else:_
###     _print('Muito Acima do Peso')_
### _print()_
_**Como podemos notar, aqui fiz as alterações "PRINT" para usar as funções de "IF, ELIF e ELSE" para gerar a mensagens de acordo como o valor do IMC do usuário.**_