Github user [MagB93](https://github.com/MagB93) has reported that the following configuration works for (Neo)vim for the Fortran Language Server using the [LanguageClient package](https://github.com/autozimu/LanguageClient-neovim).

    let g:LanguageClient_serverCommands = {
        \   'fortran': ['fortls', '--symbol_skip_mem', '--incrmental_sync', '--autocomplete_no_prefix']
        \ }
