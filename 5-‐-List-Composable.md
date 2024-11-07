## 1. Estrutura da tela
Montei usando o Scaffold no arquivo: ..\screens\list\list.kt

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

## Parâmetro appState 
Alterei a classe ..\screens\PlainTextApp.kt passando como parâmetro o appState para conseguir utilizar a navegação entre as telas.

```
composable<Screen.List>{
            ListView(
                appState = appState
            )
        }
```

## OnClick Botões
Implementei as funções onClick do Botão flutuante e dos itens da lista.

## Aplicação rodando device físico:
![Image1](https://github.com/user-attachments/assets/b516ccc5-faf1-44d4-b341-d006b876ec7f) 
![Image2](https://github.com/user-attachments/assets/658e29fc-b089-4bf7-a833-f320360bc2ab)

## Responsável:
Leonardo Barros
