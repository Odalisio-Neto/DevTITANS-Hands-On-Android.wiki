Foi preenchido o metodo checkCredentials do PreferencesViewModel com a validacao de credenciais
```
fun checkCredentials(login: String, password: String): Boolean{
    return login == preferencesState.login && password == preferencesState.password
}
```
e foi realizada a chamada e tratamento com a mensgem de erro via Toast para credenciais invalidas na acao do botao no Login
```
Button(
    onClick = {
        val name = login;
//                    println("==> login: ${System.identityHashCode(viewModel)}")
        if (name == "") {
            Toast.makeText(context, "Digite seu login", Toast.LENGTH_SHORT).show()
        } else if(viewModel.checkCredentials(login, senha)){
            navController.navigate(Screen.List)
        }else{
            Toast.makeText(context, "Login/Senha inválidos!", Toast.LENGTH_SHORT).show()
        }
    },
    shape = RoundedCornerShape(8.dp),
    colors = ButtonDefaults.buttonColors(containerColor = Color(0xFF378CC8)),
    enabled = true

) { Text("Enviar") }
```

Membro responsavel: Felipe Vilhena