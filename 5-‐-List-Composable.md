# Use o Scaffold para montar a estrutura da tela

`fun ListView(`
    `appState: JetcasterAppState`
`) {`
    `...`
    `Scaffold( modifier = Modifier.fillMaxSize(),`
        `topBar = {`
            `TopAppBar(title = { Text("PlainText") } )`
        `},`
        `floatingActionButton = {`
            `AddButton(`
                `onClick = { ... }`
            `)`
        `}`
    `)  { padding ->`
        `ListItemContent(Modifier.padding(padding), listViewState, {`
            `Toast.makeText(context, "Editar senha - ${it.name}", Toast.LENGTH_SHORT).show()`
            `val navController = appState.navController`
            `navController.navigate(Screen.EditList(it))`
        `})`
    `}`
`}`
