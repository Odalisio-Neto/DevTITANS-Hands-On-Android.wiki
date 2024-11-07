# Use o Scaffold para montar a estrutura da tela
`fun ListView(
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
                    Toast.makeText(context, "Adicionar nova senha", Toast.LENGTH_SHORT).show()
                    val navController = appState.navController
                    navController.navigate(Screen.EditList(pwd))
                }
            )
        }
    )  { padding ->
        ListItemContent(Modifier.padding(padding), listViewState, {
            Toast.makeText(context, "Editar senha - ${it.name}", Toast.LENGTH_SHORT).show()
            val navController = appState.navController
            navController.navigate(Screen.EditList(it))
        })
    }
}
`