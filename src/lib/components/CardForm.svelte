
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

	const fieldClass = 'cursor-pointer w-full h-12 px-4 rounded-xl border border-zinc-700 bg-[#111318] text-zinc-100 placeholder:text-zinc-500 focus:outline-none focus:border-red-500 focus:ring-1 focus:ring-red-500 transition-colors';
	const labelClass = 'flex items-center gap-3 text-zinc-200 italic text-sm';
	const iconClass = 'text-zinc-100 shrink-0';
</script>

<div class="relative w-full max-w-125 overflow-hidden rounded-[28px] border border-zinc-700/70 bg-[#17191f]/95 p-8 shadow-2xl">

	<!-- Decorative accents -->
	<div class="absolute -top-2 left-4 h-20 w-2 rotate-12 bg-red-600"></div>
	<div class="absolute top-5 left-10 h-12 w-1.5 rotate-12 bg-red-600"></div>

	<!-- Card Title -->
	<div class="mb-6 flex items-center gap-4 pl-5">
		<CarFront size={42} class="text-zinc-100 shrink-0" />
		<h1 class="text-3xl font-bold text-zinc-100">Car Details</h1>
	</div>

	<!-- Form -->
	<form class="grid grid-cols-2 gap-4">

		<!-- Make -->
		<div class="flex flex-col gap-2">
			<label for="make" class={labelClass}>
				<CarFront size={23} class={iconClass} />
				Make
			</label>
			<input
				type="text"
				id="make"
				name="make"
				placeholder="Enter make"
				class={fieldClass}
			/>
		</div>

		<!-- Model -->
		<div class="flex flex-col gap-2">
			<label for="model" class={labelClass}>
				<CarFront size={23} class={iconClass} />
				Model
			</label>
			<input
				type="text"
				id="model"
				name="model"
				placeholder="Enter model"
				class={fieldClass}
			/>
		</div>

		<!-- Year -->
		<div class="flex flex-col gap-2">
			<label for="year" class={labelClass}>
				<CalendarDays size={23} class={iconClass} />
				Year
			</label>
			<input
				type="number"
				id="year"
				name="year"
				min="1900"
				max={latestVehicleYear}
				placeholder="Enter year"
				class={fieldClass}
			/>
		</div>

		<!-- Mileage -->
		<div class="flex flex-col gap-2">
			<label for="mileage" class={labelClass}>
				<Gauge size={23} class={iconClass} />
				Mileage (km)
			</label>
			<input
				type="number"
				id="mileage"
				name="mileage"
				min="0"
				placeholder="e.g. 45000"
				class={fieldClass}
			/>
		</div>

		<!-- Doors -->
		<div class="flex flex-col gap-2">
			<label for="doors" class={labelClass}>
				<DoorClosed size={23} class={iconClass} />
				Number of Doors
			</label>
			<select id="doors" name="doors" class={fieldClass}>
				<option value="">Select doors</option>
				<option value="2">2</option>
				<option value="3">3</option>
				<option value="4">4</option>
				<option value="5">5</option>
			</select>
		</div>

		<!-- Horsepower -->
		<div class="flex flex-col gap-2">
			<label for="horsepower" class={labelClass}>
				<Zap size={23} class={iconClass} />
				Horsepower (HP)
			</label>
			<input
				type="number"
				id="horsepower"
				name="horsepower"
				min="1"
				placeholder="e.g. 140"
				class={fieldClass}
			/>
		</div>

		<!-- Fuel -->
		<div class="flex flex-col gap-2">
			<label for="fuelType" class={labelClass}>
				<Fuel size={23} class={iconClass} />
				Fuel Type
			</label>
			<select id="fuelType" name="fuelType" class={fieldClass}>
				<option value="">Select fuel</option>
				<option value="petrol">Gasoline</option>
				<option value="diesel">Diesel</option>
				<option value="electric">Electric</option>
				<option value="hybrid">Hybrid</option>
			</select>
		</div>

		<!-- Transmission -->
		<div class="flex flex-col gap-2">
			<label for="transmission" class={labelClass}>
				<Settings size={23} class={iconClass} />
				Transmission
			</label>
			<select id="transmission" name="transmission" class={fieldClass}>
				<option value="">Select transmission</option>
				<option value="automatic">Automatic</option>
				<option value="manual">Manual</option>
			</select>
		</div>


		<!-- Predict Button -->
		<div class="col-span-2 mt-2">
			<button
				type="button"
				class="cursor-pointer flex h-14 w-full items-center justify-center gap-3 rounded-xl bg-linear-to-r from-red-600 to-red-700 text-lg font-bold text-white shadow-lg shadow-red-900/20 transition-all hover:from-red-500 hover:to-red-600 hover:shadow-red-900/40 active:scale-[0.98]"
			>
				<TrendingUp size={25} />
				Predict Price
			</button>
		</div>

		<!-- Estimated Price -->
		<div class="mt-2 relative col-span-2 overflow-hidden rounded-xl border border-zinc-700/60 bg-[#20232a] px-5 py-5 text-center">

			<!-- Decorative accents -->
			<div class="absolute -top-2 left-2 h-16 w-2 rotate-12 bg-red-600"></div>
			<div class="absolute -bottom-3 right-5 h-16 w-2 rotate-45 bg-red-600"></div>
			<div class="absolute -bottom-3 right-10 h-16 w-2 rotate-45 bg-red-600"></div>

			<h2 class="text-4xl font-bold tracking-wide text-white">
				R$ 78.450
			</h2>
		</div>
	</form>
</div>
