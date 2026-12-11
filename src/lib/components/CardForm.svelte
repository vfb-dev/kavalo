
<script lang="ts">
	import {
		CalendarDays,
		CarFront,
		DoorClosed,
		Fuel,
		Gauge,
		Settings,
		TrendingUp,
		Zap,
	} from '@lucide/svelte';

	const latestVehicleYear = new Date().getFullYear() + 1;

	const fieldClass = 'cursor-pointer w-full h-12 px-2 sm:px-4 rounded-xl border border-zinc-700 bg-[#111318] text-zinc-100 placeholder:text-zinc-500 focus:outline-none focus:border-red-500 focus:ring-1 focus:ring-red-500 transition-colors';
	const labelClass = 'flex items-center gap-2 sm:gap-3 text-zinc-200 italic text-sm';
	const iconClass = 'text-zinc-100 shrink-0';
</script>

<div class="relative w-full max-w-125 overflow-hidden rounded-[28px] border border-zinc-700/70 bg-[#17191f]/95 p-5 shadow-2xl sm:p-8">

	<!-- Detalhes decorativos -->
	<div class="absolute -top-2 left-4 h-20 w-2 rotate-12 bg-red-600"></div>
	<div class="absolute top-5 left-10 h-12 w-1.5 rotate-12 bg-red-600"></div>

	<!-- Título do formulário -->
	<div class="mb-6 flex items-center gap-4 pl-5">
		<CarFront size={42} class="text-zinc-100 shrink-0" />
		<h1 class="text-3xl font-bold text-zinc-100">Dados do carro</h1>
	</div>

	<!-- Formulário -->
	<form class="grid grid-cols-2 gap-4">

		<!-- Marca -->
		<div class="flex flex-col gap-2">
			<label for="make" class={labelClass}>
				<CarFront size={23} class={iconClass} />
				Marca
			</label>
			<input
				type="text"
				id="make"
				name="make"
				placeholder="Ex.: Fiat"
				class={fieldClass}
			/>
		</div>

		<!-- Modelo -->
		<div class="flex flex-col gap-2">
			<label for="model" class={labelClass}>
				<CarFront size={23} class={iconClass} />
				Modelo
			</label>
			<input
				type="text"
				id="model"
				name="model"
				placeholder="Ex.: Uno"
				class={fieldClass}
			/>
		</div>

		<!-- Ano -->
		<div class="flex flex-col gap-2">
			<label for="year" class={labelClass}>
				<CalendarDays size={23} class={iconClass} />
				Ano
			</label>
			<input
				type="number"
				id="year"
				name="year"
				min="1900"
				max={latestVehicleYear}
				placeholder="Ex.: 2020"
				class={fieldClass}
			/>
		</div>

		<!-- Quilometragem -->
		<div class="flex flex-col gap-2">
			<label for="mileage" class={labelClass}>
				<Gauge size={23} class={iconClass} />
				Km rodados
			</label>
			<input
				type="number"
				id="mileage"
				name="mileage"
				min="0"
				placeholder="Ex.: 45.000"
				class={fieldClass}
			/>
		</div>

		<!-- Portas -->
		<div class="flex flex-col gap-2">
			<label for="doors" class={labelClass}>
				<DoorClosed size={23} class={iconClass} />
				Portas
			</label>
			<select id="doors" name="doors" class={fieldClass}>
				<option value="">Selecione</option>
				<option value="2">2</option>
				<option value="3">3</option>
				<option value="4">4</option>
				<option value="5">5</option>
			</select>
		</div>

		<!-- Potência -->
		<div class="flex flex-col gap-2">
			<label for="horsepower" class={labelClass}>
				<Zap size={23} class={iconClass} />
				Potência (hp)
			</label>
			<input
				type="number"
				id="horsepower"
				name="horsepower"
				min="1"
				placeholder="Ex.: 140"
				class={fieldClass}
			/>
		</div>

		<!-- Combustível -->
		<div class="flex flex-col gap-2">
			<label for="fuelType" class={labelClass}>
				<Fuel size={23} class={iconClass} />
				Combustível
			</label>
			<select id="fuelType" name="fuelType" class={fieldClass}>
				<option value="">Selecione</option>
				<option value="petrol">Gasolina</option>
				<option value="diesel">Diesel</option>
				<option value="electric">Elétrico</option>
				<option value="hybrid">Híbrido</option>
			</select>
		</div>

		<!-- Câmbio -->
		<div class="flex flex-col gap-2">
			<label for="transmission" class={labelClass}>
				<Settings size={23} class={iconClass} />
				Câmbio
			</label>
			<select id="transmission" name="transmission" class={fieldClass}>
				<option value="">Selecione</option>
				<option value="automatic">Automático</option>
				<option value="manual">Manual</option>
			</select>
		</div>


		<!-- Botão de estimativa -->
		<div class="col-span-2 mt-2">
			<button
				type="button"
				class="cursor-pointer flex h-14 w-full items-center justify-center gap-3 rounded-xl bg-linear-to-r from-red-600 to-red-700 text-lg font-bold text-white shadow-lg shadow-red-900/20 transition-all hover:from-red-500 hover:to-red-600 hover:shadow-red-900/40 active:scale-[0.98]"
			>
				<TrendingUp size={25} />
				Estimar preço
			</button>
		</div>

		<!-- Preço estimado -->
		<div class="mt-2 relative col-span-2 overflow-hidden rounded-xl border border-zinc-700/60 bg-[#20232a] px-5 py-5 text-center">

			<!-- Detalhes decorativos -->
			<div class="absolute -top-2 left-2 h-16 w-2 rotate-12 bg-red-600"></div>
			<div class="absolute -bottom-3 right-5 h-16 w-2 rotate-45 bg-red-600"></div>
			<div class="absolute -bottom-3 right-10 h-16 w-2 rotate-45 bg-red-600"></div>

			<h2 class="text-4xl font-bold tracking-wide text-white">
				R$ 78.450
			</h2>
		</div>
	</form>
</div>
