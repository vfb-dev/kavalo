<script>
    import logo from '#lib/assets/logo.svg';
</script>

<div class="bg-black/20">
    <div class="mx-auto flex w-full max-w-7xl flex-wrap items-center gap-x-6 gap-y-2 px-4 py-4 sm:px-6">
        <div class="flex items-center gap-3 sm:gap-6">
            <!-- Logo -->
            <a href="/">
                <img src={logo} alt="Kavalo" class="h-6 sm:h-8" />
            </a>

            <!-- Separador -->
            <svg xmlns="http://www.w3.org/2000/svg" width="7" height="32" viewBox="0 0 7 32">
                <path d="M5.9 1 1.1 31" fill="none" stroke="#D5D7E0" stroke-width="1" />
            </svg>

            <!-- Subtítulo -->
            <span class="text-zinc-300">Estimativa de preço de carros</span>
        </div>

        <div class="ml-auto flex items-center gap-2 sm:gap-8">
            <a href="/" class="p-2 flex border-b-2 border-red-500 text-sm text-white hover:text-white">Início</a>
            <a href="/" class="p-2 flex text-sm text-zinc-400 hover:text-white">Sobre</a>
            <a href="https://github.com/vfb-dev/kavalo" class="p-2 flex text-sm text-zinc-400 hover:text-white items-center gap-2">
                GitHub

                <svg aria-hidden="true" class="size-4.5 shrink-0" viewBox="0 0 16 16" fill="currentColor">
                    <path d="M8 0a8 8 0 0 0-2.53 15.59c.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82a7.66 7.66 0 0 1 4 0c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8 8 0 0 0 8 0Z" />
                </svg>
            </a>
        </div>
    </div>
</div>