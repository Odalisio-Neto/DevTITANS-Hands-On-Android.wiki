# Use o Scaffold para montar a estrutura da tela

1. Primeiro fiz a estrutura da tela usando o Scaffold no arquivo: ..\screens\list\list.kt

```
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ListView(
    appState: JetcasterAppState
) {
    val context = LocalContext.current
    val pwd = PasswordInfo(1,"Twitter","dev","123","teste")

    //-- DB Data Simulation
    val listOfPasswords = listOf(
        PasswordInfo(1,"Twitter","dev","123","teste"),
        PasswordInfo(1,"Facebook","devTitans","123","teste2"),
        PasswordInfo(1,"Moodle","dev.com","123","teste2"),
    )

    val listViewState = ListViewState(listOfPasswords, true)

    Scaffold( modifier = Modifier.fillMaxSize(),
        topBar = {
            TopAppBar(title = { Text("PlainText") } )
        },
        floatingActionButton = {
            AddButton(
                onClick = {
                    ....
                }
            )
        }
    )  { padding ->
        ListItemContent(Modifier.padding(padding), listViewState, {
            ...
        })
    }
}
```
2. Alterei a classe ..\screens\PlainTextApp.kt passando como parâmetro o appState para conseguir utilizar a navegação entre as telas.

```
composable<Screen.List>{
            ListView(
                appState = appState
            )
        }
```

3. Implementei as funções onClick do Botão flutuante e dos itens da lista.

4. Aplicação rodando device físico:
![Image1](https://github.com/user-attachments/assets/c3270903-8398-44ce-ba56-62a1a1ac340d)
![Image2](https://github.com/user-attachments/assets/91da4563-ec8d-467f-a4dd-498de3a07b37)

