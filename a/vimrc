" Denis@20261216
" wget https://tinyurl.com/denis0x4d-vimrc 
" curl -L -o vimrc https://tinyurl.com/denis0x4d-vimrc
"
"============ GENERAL  ============
set nocompatible
let $LANG = 'en_US'
"set noguipty "RESERVED
set modeline

set langmenu=none
if (&diff!=0)
    if has("win32")
        set guifont=Courier_New:h9
    else
        set guifont=monospace\ 9
    endif
else
    if has("win32")
        set guifont=Consolas:h11
    else
        set guifont=monospace
    endif
endif

set nolazyredraw
set virtualedit=block
set browsedir=buffer
"set clipboard+=unnamed
"set clipboard=unnamedplus
set backspace=indent,eol,start
set linebreak

filetype on 
filetype plugin on 
filetype plugin indent on
set termguicolors      
set t_Co=256          
syntax on

runtime ftplugin/man.vim
runtime macros/justify.vim 

if has("multi_byte")
    if &encoding !~? '^u'
        if &termencoding == ""
            let &termencoding = &encoding
        endif
        if has('gui_running') 
            set termencoding=utf-8 
            set encoding=utf-8
        endif
    endif
endif

set colorcolumn=120
"============= TABS ===============
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
set textwidth=0
"============= IDENTS =============
filetype indent on
set autoindent
set scrolloff=3
set nowrap
""set smartindent
"============== EDIT  =============
let c_comment_strings=1 
set showmatch
set nobackup
"set viminfo=
set nowritebackup
set noswapfile
set ignorecase 
set nowrapscan 
set incsearch
set hlsearch

"set keymap=russian-jcukenwin  
set keymap=russian-yawerty 
setlocal spelllang=
setlocal nospell
set iminsert=0 "english layout by default
set imsearch=0

"set iskeyword=@,48-57,_,192-255

set laststatus=2
set statusline=%<%f%h%m%r\ %b\ %l,%c%V\ %P
set wildmenu
set wcm=<Tab>
set showcmd
set noerrorbells
set novisualbell
set vb t_vb=
set splitbelow
set mouse=a " enable mouse support
set mousehide   " Hide the mouse when typing text
set mousemodel=popup
" Enter the Pilcrow mark by pressing Ctrl-k then PI
" The command :dig displays other digraphs you can use.
set path=.,..
set foldcolumn=5
set diffopt+=context:1

set list listchars=tab:»\ ,trail:·,eol:¶,precedes:<,extends:>
set list!
set cursorline

"==== BUFFERS AND SESSIONS ========
set hidden              
set sessionoptions=curdir,buffers,tabpages
"=======  MENU AND TOOLBAR ========
menu Encoding.CP1251   :e ++enc=cp1251<CR>
menu Encoding.CP866    :e ++enc=cp866<CR>
menu Encoding.KOI8-U   :e ++enc=koi8-u<CR>
menu Encoding.UTF-8    :e ++enc=utf-8<CR>

"============ KEYS  ===============
"" CTRL-H does SEARCH/REPLACE
if has('gui_running')
    winsize 120 40
    
    let g:screen_size_restore_pos = 1
    let g:screen_size_by_vim_instance = 1
    "set columns=999
    "set lines=999
    "set insertmode
    set guioptions-=m
    set guioptions-=T
    "source $VIMRUNTIME/mswin.vim

    noremap <silent> <C-H> :promptrepl<CR>
    vnoremap <silent> <C-H> y:promptrepl <C-R>"<CR>
    onoremap <silent> <C-H> <C-C>:promptrepl<CR>
    inoremap <silent> <C-H> <C-O>:promptrepl<CR>
    cnoremap <silent> <C-H> <C-C>:promptrepl<CR>


    let g:solarized_contrast="high"    "default value is normal
    let g:solarized_visibility="high"    "default value is normal

    silent! colorscheme solarized
    if v:errmsg !=# ''
        colorscheme morning "lunaperche
    endif   
    set background=light

    highlight SpecialKey guibg=gray90  guifg=gray
    highlight NonText guibg=gray90  guifg=gray
    hi rstStrongEmphasis term=bold cterm=bold gui=bold
    "========= VimWiki =================
    hi VimwikiHeader1 guifg=#FF0000 gui=bold 
    hi VimwikiHeader2 guifg=#00AA00 gui=bold
    hi VimwikiHeader3 guifg=#0000FF gui=bold
    hi VimwikiHeader4 guifg=#FF00FF gui=bold
    hi VimwikiHeader5 guifg=#00FFFF gui=bold
    hi VimwikiHeader6 guifg=#FFFF00 gui=bold 
else
    hi Visual term=reverse  ctermfg=black ctermbg=Yellow  
    let &t_EI = "\e[2 q" 
    let &t_SR = "\e[3 q"
    let &t_SI = "\e[0 q" 

    colorscheme morning "lunaperche
    "set background=dark
    set background=light
endif

if has("signs")
	" define a highlight colour group for bookmarks
	hi default BookmarkCol ctermbg=gray cterm=bold  guibg=gray gui=bold
	" define a bookmark / sign: just highlight the line
	sign define MyBookmark linehl=BookmarkCol text=>>

    map <silent> <F2> <ESC>:exe 'sign jump 1000 buffer='.winbufnr(0)<CR>
	map <silent> <leader>2 <ESC>:exe 'sign jump 1000 buffer='.winbufnr(0)<CR>

	map <silent> <C-F2> <ESC>:sign unplace 1000<CR>:exe 'sign place 1000 name=MyBookmark line='.line(".").' buffer='.winbufnr(0)<CR>
	map <silent> <leader>w <ESC>:sign unplace 1000 <CR>:exe 'sign place 1000 name=MyBookmark line='.line(".").' buffer='.winbufnr(0)<CR>

    map <silent> <M-F2> <ESC>:sign unplace 1000<CR>
	map <silent> <leader>s <ESC>:sign unplace 1000<CR>
endif

map <silent> <C-A> ggVG
imap <silent> <C-A> <ESC>ggVG
vnoremap <C-Insert> "+y
map <S-Insert> "+gP
cmap <S-Insert> <C-R>+
imap <silent> <C-S> <ESC>:w<CR>i
map <silent> <C-S> :w<CR>
map <C-Y> <C-R>
map <C-Z> u
imap <C-Z> <C-O>u
map <S-DEL> dd
imap <S-DEL> <esc>dd

imap <silent> <C-S-Space> <C-P>
"imap <silent> <C-S-Space> <C-X><C-U>
imap <silent> <C-Space> <C-X><C-O>
"<C-^>
map <silent> <M-o> :set list!<CR>
"          <F1> -- Help 
map <S-F1> <ESC>:cal Help()<CR>
map <silent> <leader>1 <ESC>:cal Help()<CR>
"          <F2> -- Marks: see above
map <silent> <F3> <ESC>:cal Maximize()<CR>
map <silent> <C-F3> <ESC>:cal Normalize()<CR>
map <silent> <leader>3 <ESC>:tab ball<cr>
map <silent> <S-F3> <ESC>:tab ball<cr>
map <silent> <M-F3> <ESC>:tabe<cr>
"edit file
map <silent> <F4> <ESC>:e %:h<cr> 
map <silent> <leader>4 <ESC>:e %:h<cr> 
map <silent> <S-F4> <ESC>:bd<cr>
map <silent> <C-TAB> <ESC>:tabn<cr> 
"tools
map <silent> <F5> <ESC>:VimwikiIndex<CR>
map <silent> <leader>5 <ESC>:VimwikiIndex<CR>
map <silent> <C-F5> <ESC>:cal VimwikiBackupGit()<CR>
map <silent> <S-F5> <ESC>:cal CommitGit() <CR>
map <silent> <M-F5> <ESC>:VimwikiRenumberAllLists<CR> 
map <silent> <F6> <ESC>:set filetype=markdown<CR>i
map <silent> <leader>6 <ESC>:set filetype=markdown<CR>i
map <silent> <S-F6> <ESC>gwipvip_j
imap <silent> <S-F6> <ESC>gwipvip_j i
imap <silent> <F6> <ESC>gwipvip_j i
map <silent> <C-F6> <ESC>:cal PandocMarkdownToHtml()<CR>
imap <silent> <C-F6> <ESC>:cal PandocMarkdownToHtml()<CR>
map <silent> <M-F6> <ESC>:Vimwiki2HTMLBrowse<CR>
"spelling
map <silent> <F7> <Esc>:call ChangeSpellLang()<CR>
map <silent> <leader>7 <Esc>:call ChangeSpellLang()<CR>
map <silent> <C-F7> <ESC>:tselect <TAB> 
"encoding
map <silent> <F8> :emenu Encoding.<TAB>
map <silent> <leader>8 :emenu Encoding.<TAB>
map <silent> <C-F8> <ESC>:set ft=markdown<CR> 
map <silent> <M-F8> <ESC>:set ft=vimwiki<CR>
map <silent> <S-F8> <ESC>:%! pandoc --from=vimwiki --to=markdown<CR>
"options
map <silent> <F9> :cal ShowOption()<CR>
map <silent> <leader>9 :cal ShowOption()<CR>
"RESERVER IN LINUX
map <silent> <F10> <ESC>
map <silent> <F11> <ESC>
map <silent> <F12> <ESC>
imap <silent> <F10> <ESC>
imap <silent> <F11> <ESC> 
imap <silent> <F12> <esc>
map й q
map ц w
map у e
map к r
map е t
map н y
map г u
map ш i
map щ o
map з p
map х [
map ъ ]
map ф a
map ы s
map в d
map а f
map п g
map р h
map о j
map л k
map д l
map ж ;
map э '
map я z
map ч x
map с c
map м v
map и b
map т n
map ь m

" для vim 9.0, 9.1 -- "map <S-Й> Q" etc
if v:version >= 902
    map Й Q
    map Ц W
    map У E
    map К R
    map Е T
    map Н Y
    map Г U
    map Ш I
    map Щ O
    map З P
    map Х {
    map Ъ }
    map Ф A
    map Ы S
    map В D
    map А F
    map П G
    map Р H
    map О J
    map Л K
    map Д L
    map Ж :
    map Э "
    map Я Z
    map Ч X
    map С C
    map М V
    map И B
    map Т N
    map Ь M
else
    map <S-Й> Q
    map <S-Ц> W
    map <S-У> E
    map <S-К> R
    map <S-Е> T
    map <S-Н> Y
    map <S-Г> U
    map <S-Ш> I
    map <S-Щ> O
    map <S-З> P
    map <S-Х> {
    map <S-Ъ> }
    map <S-Ф> A
    map <S-Ы> S
    map <S-В> D
    map <S-А> F
    map <S-П> G
    map <S-Р> H
    map <S-О> J
    map <S-Л> K
    map <S-Д> L
    map <S-Ж> :
    map <S-Э> "
    map <S-Я> Z
    map <S-Ч> X
    map <S-С> C
    map <S-М> V
    map <S-И> B
    map <S-Т> N
    map <S-Ь> M
endif

map <C-й> <C-q>
map <C-ц> <C-w>
map <C-у> <C-e>
map <C-к> <C-r>
map <C-е> <C-t>
map <C-н> <C-y>
map <C-г> <C-u>
map <C-ш> <C-i>
map <C-щ> <C-o>
map <C-з> <C-p>
map <C-х> <C-{>
map <C-ъ> <C-}>
map <C-ф> <C-a>
map <C-ы> <C-s>
map <C-в> <C-d>
map <C-а> <C-f>
map <C-п> <C-g>
map <C-р> <C-h>
map <C-о> <C-j>
map <C-л> <C-k>
map <C-д> <C-l>
"map <C-ж> <C-:>
map <C-э> <C-">
map <C-я> <C-z>
map <C-ч> <C-x>
map <C-с> <C-c>
map <C-м> <C-v>
map <C-и> <C-b>
map <C-т> <C-n>
map <C-ь> <C-m>


"========== FUNCTIONS =============
function Help()
  echon "   | F2 - Jump | F3 - MaxWnd| F4 - Open  | F5 - Wiki  | F6 - MD/Frmt  | F7 - Spell | F8 - Enc   | F9 - Menu  |\n"
  echon " C-| F2 - Set  | F3 - Norm  | F4 - ClsW  | F5 - Bckp  | F6 - Md2HTML  | F7 - Tag   | F8 - MD    | F9 -       |\n"
  echon " S-| F2 -      | F3 - b2tab | F4 - DelB  | F5 - Git   | F6 - Jstfy    | F7 -       | F8 - Wk2Md | F9 -       |\n"
  echon " M-| F2 - Remv | F3 - NewTb | F4 - Close | F5 - Renum | F6 - Wk2HTML  | F7 -       | F8 - Wiki  | F9 -       |\n"
  echon "| M-o - show /hide    |  C-TAB - next win | :set ff=unix       | qa/q - rec macro        |  @a - exec macro  |\n"
  echon "| C-^ - switch lang   |  C-H - srch/repl  | :set bg=dark/light | :%s/aa/bb/igc - replace | :ter - terminal   |\n"
  echon "| gwipvip_j - justify | :tab ball - 2tabs | :tabe - ed in tab  | gt/gT -  tabs           | :bd - close buf   |\n" 
  echon "| :ju/:marks - jumps  |  gg/G - begin/end | gd/gD - define     | g,/g; -  changes        |  gf - open under  |\n" 
  echon "| C-R= - calc         |  G=gg - ind. doc  | !!cm - rpl line cm | !1}sort - sort prgrph   | :e! - global undo |\n" 
  echon "| \"ayy - cpy 2 reg a  | \"Ayy - add 2 rg a | C-R - cpy frm reg  | :ls - buf list          | =%  - reindent br | \n" 
  return 1
endfunc

function ShowOption()
    if &guioptions =~# 'T' 
        set guioptions-=T 
        set guioptions-=m 
    else
        set guioptions+=T 
        set guioptions+=m 
    endif
endfunc

function Maximize()
    if has('gui_running')
        winsize 300 80
    endif
endfunc

function Normalize()
    if has('gui_running')
       winsize 120 40
    endif
endfunc

function ChangeSpellLang()
    if &spelllang =~ "en_us"
        setlocal spell spelllang=ru
        echo "spelllang: ru"
    elseif &spelllang =~ "ru"
        setlocal spell spelllang=
        setlocal nospell
        echo "spelllang: off"
    else
        setlocal spell spelllang=en_us
        echo "spelllang: en"
    endif
endfunc

function! CommitGit() abort
  new
  silent execute 'r ! git add --all && git commit'
endfunction

function! PandocMarkdownToHtml() abort
  let l:outfile =expand(vimwiki#vars#get_wikilocal('path_html').expand('%:t:r').'.html')
  let l:browser = has('win32') ? '!start ' : 'xdg-open '
  silent execute system( 'pandoc -f markdown+pipe_tables -t html -o '.shellescape(l:outfile), getline(1,'$'))
  silent execute browser.shellescape(l:outfile, 1)
endfunction

fun! s:LargeFile(force,fname)
    if a:force || getfsize(a:fname) >= g:LargeFile*1024*1024 || getfsize(a:fname) <= -2
        syn clear
        let b:eikeep = &ei
        let b:ulkeep = &ul
        let b:bhkeep = &bh
        let b:fdmkeep= &fdm
        let b:swfkeep= &swf
        set ei=FileType
        setlocal noswf bh=unload fdm=manual ul=-1
        let fname=escape(substitute(a:fname,'\','/','g'),' ')
        exe "au LargeFile BufEnter ".fname." set ul=-1"
        exe "au LargeFile BufLeave ".fname." let &ul=".b:ulkeep."|set ei=".b:eikeep
        exe "au LargeFile BufUnload ".fname." au! LargeFile * ". fname
        echomsg "***note*** handling a large file"
    endif
endfun

"============ AUTOEXEC =============
let g:acp_mappingDriven = 1
set hid "Hide abandoned buffers in order to not loose undo history
let Tlist_File_Fold_Auto_Close = 1
setlocal cm=blowfish2

let g:LargeFile= 5 " in megabytes
augroup LargeFile
au BufReadPre * call <SID>LargeFile(0,expand("<afile>"))
augroup END

set omnifunc=syntaxcomplete#Complete
set completeopt=longest,menuone

" 'jscomplete#CompleteJS',
let g:nodejs_complete_config = {
\   'js_compl_fn': 'javascriptcomplete#CompleteJS',
\  'max_node_compl_len': 15
\}

au BufNewFile,BufRead *.gsp set filetype=jsp
au BufRead,BufNewFile *.puml,*.uml,*.plantuml set filetype=plantuml
au BufRead,BufNewFile *.go set filetype=go
au BufRead,BufNewFile *.kt,*.kts,*.jet  set filetype=kotlin
au BufNewFile,BufFilePRe,BufRead *.wiki set filetype=vimwiki
au FileType javascript setlocal omnifunc=javascriptcomplete#CompleteJS
autocmd VimLeave * set noerrorbells

"=========== FOLDING ===============
set foldmethod=syntax 

"syntax indent 
set foldlevel=20 "open folds
"  ________________________________________ CUT HERE _____________________________________
"rust >>
let g:racer_cmd = "racer"
let g:rustfmt_autosave = 1
let g:racer_experimental_completer = 1
autocmd FileType rust nmap gd <Plug>(rust-def)
autocmd FileType rust nmap gs <Plug>(rust-def-split)
autocmd FileType rust nmap gx <Plug>(rust-def-vertical)
autocmd FileType rust nmap <leader>gd <Plug>(rust-doc)
"rust <<

" wiki >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

augroup EncryptedWiki
  autocmd!
  autocmd BufRead,BufNewFile,BufReadPre,FileReadPre *.wiki setl key=
augroup END

function! VimwikiBackupGit() abort
  new
  silent execute 'r! c: && cd C:\Users\demo0813\vimwiki\ && git add --all && git commit -m "Backup" && git push'
endfunction

let wiki_main = { 'auto_tags': 1,'auto_generate_tags': 1}
let wiki_main.path = '~/vimwiki/'
let wiki_main.nested_syntaxes = {'ts':'typescript','cfg':'conf' , 'sh': 'sh', 'python': 'python', 'c++': 'cpp', 'java':'java', 'js':'javascript','scala':'scala','go':'go','rust':'rust'}
let wiki_main.syntax='markdown'

let wiki_bckp = { 'auto_tags': 0,'auto_generate_tags': 0}
let wiki_bckp.path = 'f:/vimwiki/'
let wiki_bckp.nested_syntaxes = {'ts':'typescript','cfg':'conf' , 'sh': 'sh', 'python': 'python', 'c++': 'cpp', 'java':'java', 'js':'javascript','scala':'scala','go':'go','rust':'rust'}
let wiki_bckp.syntax='markdown'

let wiki_bckplnx = { 'auto_tags': 0,'auto_generate_tags': 0}
let wiki_bckplnx.path = '/media/denis/backup/vimwiki/'
let wiki_bckplnx.nested_syntaxes = {'ts':'typescript', 'cfg':'conf' ,'sh': 'sh', 'python': 'python', 'c++': 'cpp', 'java':'java', 'js':'javascript','scala':'scala','go':'go','rust':'rust'}
let wiki_bckplnx.syntax='markdown'

let wiki_book = { 'auto_tags': 0,'auto_generate_tags': 0}
let wiki_book.path = '~/vimwiki/Books'
let wiki_book.path_html = '~/vimwiki_html/Books_html'
let wiki_book.ext="md"
let wiki_book.syntax='markdown'
let wiki_book.automatic_nested_syntaxes=1
"let wiki_book.custom_wiki2html='pandoc'
"let wiki_book.custom_wiki2html_args='-f markdown -t html -o "%:p.html" "%:p"'
let wiki_book.automatic_nested_syntaxes=1

let g:vimwiki_list = [wiki_main,wiki_book,wiki_bckp]
let g:vimwiki_folding='syntax' "'expr' "'list'  "'syntax'
let g:vimwiki_global_ext = 0
let g:vimwiki_markdown_link_ext = 1

function! VimwikiLinkHandler(link)
    let link = a:link
    let handle = 0
    let web = 1
    let expl='!xdg-open '
    let browser='!google-chrome '
    if has("win32")
        let expl='silent !start explorer.exe '
        let browser='silent !start '
    endif
    if link =~# '^file://'
        let handle = 1
        let web = 0
        let link = link[7:]
        let link_infos = vimwiki#base#resolve_link(link)
    elseif link =~# '^http://'
        let handle = 1
        let web = 1
        let link_infos = vimwiki#base#resolve_link(link)
    elseif link =~# '^https://'
        let handle = 1
        let web = 1
        let link_infos = vimwiki#base#resolve_link(link)
    elseif link =~# '^wx:'
        let handle = 1 
        let web = 0
        let link = link[3:]
        let link_infos = vimwiki#base#resolve_link(link)
        let link = 'webexteams://im?space=' . link
    elseif link =~# '^cred:'
        let link_infos={'filename':'xxx'}
        let handle = 1 
        let web = -1
    endif
    if handle
        if link_infos.filename == ''
           echomsg 'Vimwiki Error: Unable to resolve link!'
           return 0
        endif
        if web == 1 
           exe expl . link
        elseif web == 0 
           exe  browser . link
        endif
        return 1
    else
        return 0
    endif
endfunction
" wiki <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<

"============= >> EOF<< ============

