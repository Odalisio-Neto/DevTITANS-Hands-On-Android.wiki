# Use o Scaffold para montar a estrutura da tela

1. Primeiro fiz a estrutura da tela usando o Scaffold no arquivo: ..\screens\list.kt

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
