3.1 - Preferencias ViewModel
 - Foi adicionado integracao com as preferencias da activity para salvar de forma persistente na aplicacao, e ingtegrado na preferencesViewmodel para manter o estado salvo nas dependencias. Foi criada a singleton Preferenceshandler para guardar a instancia do Preferences e recuperar no PreferencesViewmodel.
```class PreferencesViewModel @Inject constructor(
    handle: SavedStateHandle,
) : ViewModel() {
    val preferences = PreferencesHandler.preferences!!
    var preferencesState by mutableStateOf(loadFromPreferences(preferences))
        private set

    fun updateLogin(login: String) {
        preferencesState = preferencesState.copy(login=login)
        preferences.edit {
            putString("login", login)
        }
    }

    fun updatePassword(password: String) {
        preferencesState = preferencesState.copy(password=password)
        preferences.edit {
            putString("password", password)
        }
    }

    fun updatePreencher(preencher: Boolean) {
        preferencesState = preferencesState.copy(preencher=preencher)
        preferences.edit {
            putBoolean("preencher", preencher)
        }
    }

    fun checkCredentials(login: String, password: String): Boolean{
        return login == preferencesState.login && password == preferencesState.password
    }
}

fun loadFromPreferences(preferences: SharedPreferences) :PreferencesState {
    return PreferencesState(
        preferences.getString("login", "devtitans")!!,
        preferences.getString("password", "123")!!,
        preferences.getBoolean("preencher", true),
    )
}```

3.2 - Preferencias Navegação
Foi adicionada a entrada no Navhost em PlainTextApp.kt

```composable<Screen.Preferences>() {
            SettingsScreen(
                navController = appState.navController,
                viewModel=preferencesViewModel,
            )
        }```

3.3 - Preferencias Composable
Foi vinculado aos items a chamada ao viewModel para atualizar os estados, e tbm lido o estado do viewmodel para dar visibilidade do estado inicial no processo de edicao

```@Composable
fun SettingsContent(modifier: Modifier = Modifier, viewModel: PreferencesViewModel) {
//    println("==> settings: ${System.identityHashCode(viewModel)}")
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp)
            .verticalScroll(rememberScrollState())){

        PreferenceInput(
            title = "Preencher Login",
            label = "Login",
            fieldValue = viewModel.preferencesState.login,
            summary = "Preencher login na tela inicial"
        ){
            viewModel.updateLogin(it)
        }

        PreferenceInput(
            title = "Setar Senha",
            label = "Label",
            fieldValue = viewModel.preferencesState.password,
            summary = "Senha para entrar no sistema"
        ){
            viewModel.updatePassword(it)
        }

        PreferenceItem(
            title = "Preencher Login",
            summary = "Preencher login na tela inicial",
            onClick = {
                viewModel.updatePreencher(!viewModel.preferencesState.preencher)
            },
            control = {
                Switch(
                    checked = viewModel.preferencesState.preencher, // deve ler o estado que representa se o switch está ligado ou não
                    onCheckedChange = {
                        // deve alterar o estado que representa se o switch está ligado ou não
                        viewModel.updatePreencher(!viewModel.preferencesState.preencher)
                    }
                )
            }
        )
    }
}```

Membro responsavel: Felipe Vilhena