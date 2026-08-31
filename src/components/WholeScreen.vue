<template>
  <div
      class="h-screen w-screen bg-slate-100 text-slate-900 flex flex-col overflow-hidden select-none"
  >
    <!-- =========================================================
         PARTNER SELECTION SCREEN
    ========================================================== -->
    <template v-if="partnerScreen">
      <header
          class="h-20 shrink-0 bg-slate-900 text-white px-6 flex items-center justify-between shadow-lg"
      >
        <div>
          <h1 class="text-2xl font-bold tracking-tight">
            Select Partner
          </h1>

          <p class="text-sm text-slate-400">
            Search by ID, JMB, name, type, address, city, phone or note
          </p>
        </div>

        <button
            @click="closePartnerScreen"
            class="h-12 px-6 rounded-xl bg-white/10 hover:bg-white/15 font-bold active:scale-95 transition-all"
        >
          ← Back to Order
        </button>
      </header>

      <main
          :class="[
          'flex-1 min-h-0 p-6 flex flex-col transition-all duration-200',
          partnerKeyboardOpen ? 'pb-[330px]' : ''
        ]"
      >
        <div class="shrink-0 mb-5">
          <div class="relative">
            <span
                class="absolute left-5 top-1/2 -translate-y-1/2 text-2xl text-slate-400 pointer-events-none"
            >
              🔎
            </span>

            <input
                ref="partnerSearchInput"
                v-model="partnerSearch"
                type="text"
                readonly
                @click="openPartnerKeyboard"
                placeholder="Search partners..."
                class="w-full h-16 pl-14 pr-14 rounded-2xl bg-white border-2 border-slate-200 focus:border-blue-500 focus:outline-none text-xl font-semibold shadow-sm cursor-pointer"
            />

            <button
                v-if="partnerSearch"
                @click.stop="partnerClearSearch"
                class="absolute right-4 top-1/2 -translate-y-1/2 w-10 h-10 rounded-xl bg-slate-100 text-slate-500 font-bold text-xl active:scale-90"
            >
              ×
            </button>
          </div>
        </div>

        <div class="flex-1 min-h-0 overflow-y-auto">
          <div
              v-if="filteredPartners.length"
              class="grid grid-cols-1 xl:grid-cols-2 gap-4"
          >
            <button
                v-for="partner in filteredPartners"
                :key="partner.id"
                @click="selectPartner(partner)"
                class="w-full text-left bg-white border-2 border-slate-200 rounded-3xl p-5 hover:border-blue-400 hover:bg-blue-50 active:scale-[0.99] transition-all shadow-sm"
            >
              <div class="flex items-center gap-4">
                <div
                    class="w-16 h-16 shrink-0 rounded-2xl bg-blue-100 text-blue-700 flex flex-col items-center justify-center"
                >
                  <span class="text-[10px] uppercase font-bold tracking-wider">
                    ID
                  </span>

                  <span class="text-lg font-black">
                    {{ partner.id }}
                  </span>
                </div>

                <div class="min-w-0 flex-1">
                  <div class="text-xl font-black truncate">
                    {{ partner.name }}
                  </div>

                  <div class="flex items-center gap-2 mt-2 text-slate-600">
                    <span>📍</span>

                    <span class="font-semibold truncate">
                      {{ partner.address }}
                    </span>
                  </div>

                  <div class="flex items-center gap-2 mt-1 text-slate-400">
                    <span>🏙️</span>

                    <span class="font-medium">
                      {{ partner.city }}
                    </span>
                  </div>
                </div>

                <div class="text-3xl text-slate-300">
                  ›
                </div>
              </div>
            </button>
          </div>

          <div
              v-else
              class="h-full flex flex-col items-center justify-center text-center text-slate-400"
          >
            <div class="text-6xl mb-5">
              🔎
            </div>

            <div class="text-xl font-bold text-slate-500">
              No partners found
            </div>

            <div class="mt-2">
              Try searching by another partner detail
            </div>
          </div>
        </div>
      </main>

      <!-- TOUCH KEYBOARD -->
      <Transition name="keyboard">
        <div
            v-if="partnerKeyboardOpen"
            class="fixed inset-x-0 bottom-0 z-[60] bg-slate-900 border-t border-white/10 shadow-[0_-20px_60px_rgba(0,0,0,0.35)] px-5 pt-4 pb-5"
        >
          <div class="max-w-[1100px] mx-auto">
            <div class="flex items-center justify-between mb-3">
              <div>
                <div
                    class="text-xs font-bold uppercase tracking-widest text-slate-500"
                >
                  Touch Keyboard
                </div>

                <div class="text-white font-semibold">
                  Type to search partners
                </div>
              </div>

              <button
                  @click="closePartnerKeyboard"
                  class="h-11 px-5 rounded-xl bg-white/10 hover:bg-white/15 text-white font-bold active:scale-95"
              >
                Done
              </button>
            </div>

            <div
                class="mb-3 h-10 px-4 rounded-xl bg-slate-800 border border-slate-700 flex items-center text-slate-300 font-semibold truncate"
            >
              {{ partnerSearch || 'Start typing...' }}
            </div>

            <div class="grid grid-cols-10 gap-2 mb-2">
              <button
                  v-for="key in partnerKeyboardRows[0]"
                  :key="key"
                  @click="pressPartnerKey(key)"
                  class="h-12 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-xl font-bold active:scale-95 transition-all"
              >
                {{ key }}
              </button>
            </div>

            <div class="grid grid-cols-10 gap-2 mb-2">
              <button
                  v-for="key in partnerKeyboardRows[1]"
                  :key="key"
                  @click="pressPartnerKey(key)"
                  class="h-12 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-lg font-bold active:scale-95 transition-all"
              >
                {{ key }}
              </button>
            </div>

            <div class="grid grid-cols-9 gap-2 px-[5%] mb-2">
              <button
                  v-for="key in partnerKeyboardRows[2]"
                  :key="key"
                  @click="pressPartnerKey(key)"
                  class="h-12 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-lg font-bold active:scale-95 transition-all"
              >
                {{ key }}
              </button>
            </div>

            <div class="grid grid-cols-9 gap-2 px-[10%] mb-2">
              <button
                  v-for="key in partnerKeyboardRows[3]"
                  :key="key"
                  @click="pressPartnerKey(key)"
                  class="h-12 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-lg font-bold active:scale-95 transition-all"
              >
                {{ key }}
              </button>
            </div>

            <div class="grid grid-cols-12 gap-2">
              <button
                  @click="partnerClearSearch"
                  class="col-span-2 h-12 rounded-xl bg-red-500/20 border border-red-500/20 text-red-300 font-bold active:scale-95"
              >
                Clear
              </button>

              <button
                  @click="pressPartnerKey(' ')"
                  class="col-span-6 h-12 rounded-xl bg-slate-700 hover:bg-slate-600 text-white font-bold active:scale-95"
              >
                Space
              </button>

              <button
                  @click="partnerBackspace"
                  class="col-span-2 h-12 rounded-xl bg-slate-600 hover:bg-slate-500 text-white font-bold text-xl active:scale-95"
              >
                ←
              </button>

              <button
                  @click="closePartnerKeyboard"
                  class="col-span-2 h-12 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold active:scale-95"
              >
                Done
              </button>
            </div>
          </div>
        </div>
      </Transition>
    </template>

    <!-- =========================================================
         NORMAL POS SCREEN
    ========================================================== -->
    <template v-else>
      <!-- NORMAL POS LAYOUT
           The order sidebar is a full-height right column.
           It intentionally spans the category, group and product areas.
      -->
      <div class="flex-1 min-h-0 w-full flex overflow-hidden">
        <!-- LEFT POS AREA -->
        <div class="flex-1 min-w-0 h-full flex flex-col overflow-hidden">
          <!-- TOP HEADER -->
          <header
              class="h-20 shrink-0 bg-slate-900 text-white px-6 flex items-center justify-between shadow-lg"
          >
            <div>
              <h1 class="text-2xl font-bold tracking-tight">
                Cash Register
              </h1>

              <p class="text-sm text-slate-400">
                Touch POS · Demo
              </p>
            </div>

            <div class="flex items-center gap-3">
              <div
                  v-if="selectedPartner"
                  class="px-4 py-2 rounded-xl bg-blue-500/15 border border-blue-400/20"
              >
            <span class="text-xs text-blue-300">
              Partner
            </span>

                <div class="font-semibold text-white">
                  {{ selectedPartner.id }} · {{ selectedPartner.name }}
                </div>
              </div>

              <div class="px-4 py-2 rounded-xl bg-slate-800">
            <span class="text-xs text-slate-400">
              Cashier
            </span>

                <div class="font-semibold">
                  John Doe
                </div>
              </div>

              <button
                  class="h-12 px-5 rounded-xl bg-red-500/15 text-red-300 border border-red-500/20 font-semibold active:scale-95"
                  @click="clearCart"
              >
                Clear
              </button>
            </div>
          </header>

          <!-- CATEGORY HEADER -->
          <section
              class="shrink-0 bg-white border-b border-slate-200 px-6 py-4"
          >
            <div class="flex items-center gap-4 mb-3">
          <span
              class="text-xs font-bold uppercase tracking-widest text-slate-400"
          >
            01 · Category
          </span>

              <div class="h-px flex-1 bg-slate-200"></div>
            </div>

            <div class="grid grid-cols-6 gap-3">
              <button
                  v-for="category in categories"
                  :key="category.id"
                  @click="selectCategory(category)"
                  :class="[
              'h-16 rounded-2xl px-4 flex items-center justify-center gap-3 font-bold text-lg transition-all active:scale-95',
              selectedCategory?.id === category.id
                ? 'bg-blue-600 text-white shadow-lg shadow-blue-200 ring-2 ring-blue-600 ring-offset-2'
                : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
            ]"
              >
            <span class="text-2xl">
              {{ category.icon }}
            </span>

                {{ category.name }}
              </button>
            </div>
          </section>

          <!-- GROUP HEADER -->
          <section
              class="shrink-0 bg-white px-6 py-4 border-b border-slate-200"
          >
            <div class="flex items-center gap-4 mb-3">
          <span
              class="text-xs font-bold uppercase tracking-widest text-slate-400"
          >
            02 · Group
          </span>

              <div class="h-px flex-1 bg-slate-200"></div>

              <span
                  v-if="selectedCategory"
                  class="text-sm font-semibold text-blue-600"
              >
            {{ selectedCategory.name }}
          </span>
            </div>

            <div
                v-if="selectedCategory"
                class="flex gap-3 overflow-x-auto pb-1"
            >
              <button
                  v-for="group in selectedCategory.groups"
                  :key="group.id"
                  @click="selectGroup(group)"
                  :class="[
              'min-w-[150px] h-14 rounded-2xl px-5 font-bold transition-all active:scale-95',
              selectedGroup?.id === group.id
                ? 'bg-slate-900 text-white shadow-md'
                : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
            ]"
              >
                {{ group.name }}
              </button>
            </div>

            <div
                v-else
                class="h-14 rounded-2xl bg-slate-100 flex items-center justify-center text-slate-400 font-semibold"
            >
              Select a category first
            </div>
          </section>

          <!-- PRODUCTS -->
          <main class="flex-1 min-h-0 p-5 flex overflow-hidden">
            <section
                class="flex-1 min-w-0 bg-white rounded-3xl shadow-sm border border-slate-200 p-5 flex flex-col"
            >
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h2 class="text-xl font-bold">
                    {{ selectedGroup?.name || 'Products' }}
                  </h2>

                  <p class="text-sm text-slate-400 mt-1">
                    {{
                      selectedGroup
                          ? 'Tap an item to add it · Shift + tap for options'
                          : 'Choose a category and group'
                    }}
                  </p>
                </div>

                <div
                    v-if="selectedGroup"
                    class="text-sm font-semibold text-slate-400"
                >
                  {{ selectedGroup.items.length }} items
                </div>
              </div>

              <div
                  v-if="selectedGroup"
                  class="flex-1 min-h-0 flex flex-col"
              >
                <!-- PAGINATION ABOVE ITEMS -->
                <div
                    v-if="totalPages > 1"
                    class="shrink-0 flex items-center justify-center mb-4"
                >
                  <div class="flex items-center gap-2">
                    <button
                        @click="previousPage"
                        :disabled="currentPage === 1"
                        class="w-11 h-11 rounded-xl bg-slate-100 text-slate-600 font-bold text-xl disabled:opacity-30 active:scale-90"
                    >
                      ‹
                    </button>

                    <button
                        v-for="page in totalPages"
                        :key="page"
                        @click="goToPage(page)"
                        :class="[
                    'w-11 h-11 rounded-xl font-bold active:scale-90 transition-all',
                    currentPage === page
                      ? 'bg-blue-600 text-white shadow-lg shadow-blue-200'
                      : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
                  ]"
                    >
                      {{ page }}
                    </button>

                    <button
                        @click="nextPage"
                        :disabled="currentPage === totalPages"
                        class="w-11 h-11 rounded-xl bg-slate-100 text-slate-600 font-bold text-xl disabled:opacity-30 active:scale-90"
                    >
                      ›
                    </button>
                  </div>
                </div>

                <div
                    v-else
                    class="shrink-0 flex justify-end mb-4"
                >
                  <div
                      class="px-4 py-2 rounded-xl bg-slate-100 text-xs font-semibold text-slate-400"
                  >
                    {{ selectedGroup.items.length }} items
                  </div>
                </div>

                <!-- PRODUCT GRID -->
                <div class="flex-1 min-h-0">
                  <div
                      class="grid grid-cols-4 grid-rows-2 gap-4 h-full"
                  >
                    <button
                        v-for="item in paginatedItems"
                        :key="item.id"
                        @click="addItem(item)"
                        @click.shift.prevent="openItemDialog(item)"
                        class="group min-h-0 rounded-2xl border-2 border-slate-100 bg-slate-50 p-4 text-left hover:border-blue-400 hover:bg-blue-50 active:scale-[0.97] transition-all"
                    >
                      <div
                          class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-2xl mb-3"
                      >
                        {{ item.icon }}
                      </div>

                      <div class="font-bold text-lg leading-tight">
                        {{ item.name }}
                      </div>

                      <div
                          class="mt-2 text-blue-600 font-extrabold text-xl"
                      >
                        {{ formatMoney(item.price) }}
                      </div>
                    </button>
                  </div>
                </div>
              </div>

              <div
                  v-else
                  class="flex-1 flex flex-col items-center justify-center text-center text-slate-400"
              >
                <div class="text-6xl mb-5">
                  🛒
                </div>

                <div class="text-xl font-bold text-slate-500">
                  Ready for order
                </div>

                <div class="mt-2">
                  Select a category and group above
                </div>
              </div>
            </section>
          </main>
        </div>

        <!-- FULL-HEIGHT RIGHT ORDER SIDEBAR -->
        <!-- CART -->
        <aside
            class="w-[440px] shrink-0 h-full bg-white border-l border-slate-200 shadow-2xl flex flex-col overflow-hidden"
        >
          <!-- CART HEADER -->
          <div
              class="px-5 py-4 bg-slate-900 text-white shrink-0"
          >
            <div class="flex items-center justify-between">
              <div>
                <h2 class="text-xl font-bold">
                  Current Order
                </h2>

                <p class="text-sm text-slate-400">
                  {{ cart.length }}
                  line{{ cart.length === 1 ? '' : 's' }}
                </p>
              </div>

              <div
                  class="h-11 min-w-11 px-3 rounded-xl bg-white/10 flex items-center justify-center font-bold"
              >
                #001
              </div>
            </div>

            <div
                v-if="selectedPartner"
                class="mt-3 px-3 py-2 rounded-xl bg-blue-500/10 border border-blue-400/10"
            >
              <div
                  class="text-[10px] uppercase tracking-widest text-blue-300 font-bold"
              >
                Selected Partner
              </div>

              <div class="text-sm font-bold text-white truncate">
                {{ selectedPartner.id }} · {{ selectedPartner.name }}
              </div>
            </div>
          </div>

          <!-- CART ITEMS
               Extended all the way to the top of the available
               cart area, with totals/actions below it.
          -->
          <div
              class="flex-1 min-h-0 overflow-y-auto p-4 space-y-3"
          >
            <div
                v-if="!cart.length"
                class="h-full flex flex-col items-center justify-center text-slate-400"
            >
              <div class="text-5xl mb-3">
                🧾
              </div>

              <p class="font-semibold">
                No items yet
              </p>
            </div>

            <div
                v-for="line in cart"
                :key="line.key"
                class="rounded-2xl border border-slate-200 p-3 bg-slate-50"
            >
              <div class="flex gap-3">
                <div
                    class="w-11 h-11 shrink-0 rounded-xl bg-white flex items-center justify-center text-xl shadow-sm"
                >
                  {{ line.icon }}
                </div>

                <div class="min-w-0 flex-1">
                  <div class="flex justify-between gap-2">
                    <div class="font-bold truncate">
                      {{ line.name }}
                    </div>

                    <button
                        class="text-slate-400 hover:text-red-500 text-xl leading-none"
                        @click="removeLine(line)"
                    >
                      ×
                    </button>
                  </div>

                  <div class="text-sm text-slate-400">
                    {{ formatMoney(line.price) }} each
                  </div>

                  <div
                      class="flex items-center justify-between mt-3"
                  >
                    <div class="flex items-center gap-2">
                      <button
                          @click="changeQuantity(line, -1)"
                          class="w-9 h-9 rounded-xl bg-white border border-slate-200 font-bold text-lg active:scale-90"
                      >
                        −
                      </button>

                      <span class="w-8 text-center font-bold">
                        {{ line.quantity }}
                      </span>

                      <button
                          @click="changeQuantity(line, 1)"
                          class="w-9 h-9 rounded-xl bg-white border border-slate-200 font-bold text-lg active:scale-90"
                      >
                        +
                      </button>
                    </div>

                    <div class="text-right">
                      <div
                          v-if="line.discount > 0"
                          class="text-xs text-red-500 font-semibold"
                      >
                        -{{ line.discount }}%
                      </div>

                      <div class="font-extrabold">
                        {{ formatMoney(lineTotal(line)) }}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- CART FOOTER -->
          <div
              class="border-t border-slate-200 p-5 bg-slate-50 shrink-0"
          >
            <!-- TOTALS -->
            <div class="space-y-2 text-sm">
              <div
                  class="flex justify-between text-slate-500"
              >
                <span>Subtotal</span>
                <span>{{ formatMoney(subtotal) }}</span>
              </div>

              <div
                  class="flex justify-between text-slate-500"
              >
                <span>Discount</span>

                <span class="text-red-500">
                  -{{ formatMoney(totalDiscount) }}
                </span>
              </div>
            </div>

            <div
                class="border-t border-slate-200 my-4"
            ></div>

            <div
                class="flex items-end justify-between mb-5"
            >
              <span class="font-bold text-slate-500">
                TOTAL
              </span>

              <span
                  class="text-4xl font-black tracking-tight"
              >
                {{ formatMoney(total) }}
              </span>
            </div>

            <!-- PRIMARY ACTIONS
                 Clear and Pay remain together at the top.
            -->
            <div class="grid grid-cols-2 gap-2">
              <button
                  @click="cancelOrder"
                  :disabled="!cart.length && !selectedPartner"
                  :class="[
                  'h-14 rounded-2xl font-bold active:scale-95 transition-all',
                  !cart.length && !selectedPartner
                    ? 'bg-slate-100 text-slate-300 cursor-not-allowed'
                    : 'bg-red-50 text-red-600 border-2 border-red-100 hover:bg-red-100'
                ]"
              >
                Cancel
              </button>

              <button
                  @click="openPaymentDialog"
                  :disabled="!cart.length"
                  class="h-14 rounded-2xl bg-emerald-500 text-white font-bold text-lg shadow-lg shadow-emerald-100 disabled:opacity-40 disabled:shadow-none active:scale-95"
              >
                Pay {{ formatMoney(total) }}
              </button>
            </div>

            <!-- PARTNER -->
            <button
                @click="partnerButtonAction"
                :class="[
                'w-full h-12 mt-2 rounded-2xl font-bold active:scale-95 transition-all',
                selectedPartner
                  ? 'bg-amber-50 text-amber-600 border-2 border-amber-100 hover:bg-amber-100'
                  : 'bg-white text-slate-700 border-2 border-slate-200 hover:bg-slate-100'
              ]"
            >
              {{
                selectedPartner
                    ? 'Remove Partner'
                    : 'Select Partner'
              }}
            </button>

            <!-- EXTRA OPTIONS -->
            <button
                @click="openExtraOptions"
                class="w-full h-12 mt-2 rounded-2xl bg-white border-2 border-slate-200 text-slate-700 font-bold hover:bg-slate-100 active:scale-95 transition-all"
            >
              ⚙️ Extra Options
            </button>

            <!-- SEND TO TABLE -->
            <button
                @click="openTableDialog"
                class="w-full h-12 mt-2 rounded-2xl bg-indigo-50 border-2 border-indigo-100 text-indigo-700 font-bold hover:bg-indigo-100 active:scale-95 transition-all"
            >
              🪑 Send To Table
            </button>
          </div>
        </aside>
      </div>
    </template>

    <!-- =========================================================
         PRODUCT OPTIONS / DISCOUNT DIALOG
    ========================================================== -->
    <div
        v-if="dialog.open"
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-50 p-6"
        @click.self="closeDialog"
    >
      <div
          class="w-full max-w-[470px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-6 py-5 bg-slate-900 text-white">
          <div class="flex items-center gap-4">
            <div
                class="w-14 h-14 rounded-2xl bg-white/10 flex items-center justify-center text-3xl"
            >
              {{ dialog.item?.icon }}
            </div>

            <div>
              <h3 class="text-xl font-bold">
                {{ dialog.item?.name }}
              </h3>

              <p class="text-slate-400">
                Unit price
                {{ formatMoney(dialog.item?.price || 0) }}
              </p>
            </div>
          </div>
        </div>

        <div class="p-6">
          <div class="mb-5">
            <div class="flex items-center justify-between mb-2">
              <label
                  class="text-sm font-bold uppercase tracking-wide text-slate-400"
              >
                Amount
              </label>

              <span class="text-sm font-semibold text-slate-400">
                Quantity
              </span>
            </div>

            <div class="flex items-center gap-3">
              <button
                  @click="
                  dialog.amount = Math.max(
                    1,
                    dialog.amount - 1
                  )
                "
                  class="w-16 h-14 rounded-2xl bg-slate-100 text-2xl font-bold active:scale-95"
              >
                −
              </button>

              <div
                  class="h-14 flex-1 rounded-2xl border-2 border-slate-200 flex items-center justify-center text-2xl font-black"
              >
                {{ dialog.amount }}
              </div>

              <button
                  @click="dialog.amount++"
                  class="w-16 h-14 rounded-2xl bg-slate-100 text-2xl font-bold active:scale-95"
              >
                +
              </button>
            </div>
          </div>

          <div class="mb-4">
            <div class="flex items-center justify-between mb-2">
              <label
                  class="text-sm font-bold uppercase tracking-wide text-slate-400"
              >
                Discount
              </label>

              <button
                  @click="resetDiscount"
                  class="text-sm font-bold text-red-500 px-2 py-1"
              >
                Reset
              </button>
            </div>

            <div
                class="h-20 rounded-2xl bg-slate-900 text-white px-5 flex items-center justify-end"
            >
              <span class="text-4xl font-black tracking-tight">
                {{ discountDisplay }}
              </span>

              <span class="ml-2 text-2xl font-bold text-slate-400">
                %
              </span>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-3">
            <button
                v-for="key in numpadKeys"
                :key="key"
                @click="pressDiscountKey(key)"
                :class="[
                'h-16 rounded-2xl font-black text-2xl active:scale-95 transition-transform',
                key === 'RESET'
                  ? 'bg-red-50 text-red-500 border border-red-100'
                  : key === '.'
                    ? 'bg-slate-200 text-slate-800'
                    : 'bg-slate-100 text-slate-900 hover:bg-slate-200'
              ]"
            >
              {{ key === 'RESET' ? 'C' : key }}
            </button>
          </div>

          <div
              class="rounded-2xl bg-blue-50 border border-blue-100 p-4 mt-5"
          >
            <div class="flex justify-between text-sm text-slate-500">
              <span>
                {{ dialog.amount }} ×
                {{ formatMoney(dialog.item?.price || 0) }}
              </span>

              <span>
                {{ formatMoney(dialogGross) }}
              </span>
            </div>

            <div class="flex justify-between mt-2">
              <span class="text-sm text-red-500 font-semibold">
                Discount ({{ dialogDiscount }}%)
              </span>

              <span class="text-sm text-red-500 font-semibold">
                -{{ formatMoney(dialogDiscountAmount) }}
              </span>
            </div>

            <div
                class="border-t border-blue-100 mt-3 pt-3 flex justify-between items-center"
            >
              <span class="font-bold">
                Line Total
              </span>

              <span class="text-2xl font-black text-blue-600">
                {{ formatMoney(dialogPreview) }}
              </span>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-3 mt-5">
            <button
                @click="closeDialog"
                class="h-14 rounded-2xl bg-slate-100 font-bold text-slate-700 active:scale-95"
            >
              Cancel
            </button>

            <button
                @click="confirmDialog"
                class="h-14 rounded-2xl bg-blue-600 text-white font-bold text-lg shadow-lg shadow-blue-200 active:scale-95"
            >
              Add to Order
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- =========================================================
         PAYMENT METHOD DIALOG
    ========================================================== -->
    <div
        v-if="
        paymentDialog.open &&
        paymentDialog.step === 'method'
      "
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-[70] p-6"
    >
      <div
          class="w-full max-w-[620px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-7 py-6 bg-slate-900 text-white">
          <div class="flex items-center justify-between">
            <div>
              <div
                  class="text-sm font-bold uppercase tracking-widest text-slate-400"
              >
                Payment
              </div>

              <h2 class="text-3xl font-black mt-1">
                Choose payment method
              </h2>
            </div>

            <div class="text-right">
              <div class="text-sm text-slate-400">
                Total
              </div>

              <div class="text-3xl font-black">
                {{ formatMoney(total) }}
              </div>
            </div>
          </div>
        </div>

        <div class="p-7">
          <div class="grid grid-cols-2 gap-4">
            <button
                v-for="method in paymentMethods"
                :key="method.id"
                @click="selectPaymentMethod(method)"
                class="h-32 rounded-3xl border-2 border-slate-200 bg-slate-50 hover:border-blue-400 hover:bg-blue-50 active:scale-[0.97] transition-all flex flex-col items-center justify-center"
            >
              <div class="text-4xl mb-2">
                {{ method.icon }}
              </div>

              <div class="font-black text-lg">
                {{ method.name }}
              </div>

              <div class="text-xs text-slate-400 mt-1">
                {{ method.description }}
              </div>
            </button>
          </div>

          <button
              @click="closePaymentDialog"
              class="w-full h-14 rounded-2xl bg-slate-100 text-slate-700 font-bold mt-5 active:scale-95"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>

    <!-- =========================================================
         PAYMENT AMOUNT DIALOG
    ========================================================== -->
    <div
        v-if="
        paymentDialog.open &&
        paymentDialog.step === 'amount'
      "
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-[70] p-6"
    >
      <div
          class="w-full max-w-[540px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-7 py-5 bg-slate-900 text-white">
          <div class="flex items-center justify-between">
            <div>
              <div
                  class="text-sm font-bold uppercase tracking-widest text-slate-400"
              >
                {{ paymentDialog.method?.icon }}
                {{ paymentDialog.method?.name }}
              </div>

              <h2 class="text-2xl font-black mt-1">
                Enter payment
              </h2>
            </div>

            <button
                @click="paymentDialog.step = 'method'"
                class="h-11 px-4 rounded-xl bg-white/10 text-sm font-bold"
            >
              Change
            </button>
          </div>
        </div>

        <div class="p-6">
          <div class="grid grid-cols-3 gap-3 mb-5">
            <div class="rounded-2xl bg-slate-100 p-4">
              <div
                  class="text-xs uppercase tracking-wide font-bold text-slate-400"
              >
                Current Total
              </div>

              <div class="text-xl font-black mt-2">
                {{ formatMoney(total) }}
              </div>
            </div>

            <div
                class="rounded-2xl bg-blue-50 border border-blue-100 p-4"
            >
              <div
                  class="text-xs uppercase tracking-wide font-bold text-blue-400"
              >
                Amount Paid
              </div>

              <div class="text-xl font-black text-blue-600 mt-2">
                {{ formatMoney(amountPaidValue) }}
              </div>
            </div>

            <div
                :class="[
                'rounded-2xl p-4 border',
                amountOwed > 0
                  ? 'bg-amber-50 border-amber-100'
                  : amountOwedToCustomer > 0
                    ? 'bg-emerald-50 border-emerald-100'
                    : 'bg-slate-50 border-slate-200'
              ]"
            >
              <div
                  :class="[
                  'text-xs uppercase tracking-wide font-bold',
                  amountOwed > 0
                    ? 'text-amber-500'
                    : amountOwedToCustomer > 0
                      ? 'text-emerald-500'
                      : 'text-slate-400'
                ]"
              >
                Amount Owed
              </div>

              <div
                  :class="[
                  'text-xl font-black mt-2',
                  amountOwed > 0
                    ? 'text-amber-600'
                    : amountOwedToCustomer > 0
                      ? 'text-emerald-600'
                      : 'text-slate-600'
                ]"
              >
                {{ formatMoney(amountOwedDisplay) }}
              </div>

              <div
                  v-if="amountOwedToCustomer > 0"
                  class="text-[10px] font-bold uppercase tracking-wide text-emerald-500 mt-1"
              >
                To customer
              </div>
            </div>
          </div>

          <div
              v-if="amountOwedToCustomer > 0"
              class="rounded-2xl bg-emerald-50 border border-emerald-200 p-4 mb-5 flex items-center justify-between"
          >
            <div>
              <div class="text-sm font-bold text-emerald-600">
                Change to customer
              </div>

              <div class="text-xs text-emerald-500 mt-1">
                Return this amount to the customer
              </div>
            </div>

            <div class="text-3xl font-black text-emerald-600">
              {{ formatMoney(amountOwedToCustomer) }}
            </div>
          </div>

          <div class="mb-4">
            <div
                class="h-20 rounded-2xl bg-slate-900 text-white px-5 flex items-center justify-end"
            >
              <span class="text-4xl font-black tracking-tight">
                {{ paidDisplay }}
              </span>

              <span class="ml-3 text-2xl font-bold text-slate-400">
                €
              </span>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-3">
            <button
                v-for="key in paymentNumpadKeys"
                :key="key"
                @click="pressPaymentKey(key)"
                :class="[
                'h-16 rounded-2xl font-black active:scale-95 transition-transform',
                key === 'EXACT'
                  ? 'col-span-2 bg-emerald-500 text-white shadow-lg shadow-emerald-100 text-lg'
                  : key === 'RESET'
                    ? 'bg-red-50 text-red-500 border border-red-100 text-lg'
                    : key === '.'
                      ? 'bg-slate-200 text-slate-800 text-2xl'
                      : 'bg-slate-100 text-slate-900 hover:bg-slate-200 text-2xl'
              ]"
            >
              {{
                key === 'EXACT'
                    ? '✓ Exact Amount'
                    : key === 'RESET'
                        ? 'C'
                        : key
              }}
            </button>
          </div>

          <div class="grid grid-cols-2 gap-3 mt-5">
            <button
                @click="closePaymentDialog"
                class="h-14 rounded-2xl bg-slate-100 font-bold text-slate-700 active:scale-95"
            >
              Cancel
            </button>

            <button
                @click="completePayment"
                :disabled="amountOwed > 0"
                :class="[
                'h-14 rounded-2xl font-bold text-lg active:scale-95 transition-all',
                amountOwed > 0
                  ? 'bg-slate-200 text-slate-400 cursor-not-allowed'
                  : 'bg-emerald-500 text-white shadow-lg shadow-emerald-100'
              ]"
            >
              Complete Payment
            </button>
          </div>

          <div class="text-center text-xs text-slate-400 mt-4">
            Enter the amount received from the customer
          </div>
        </div>
      </div>
    </div>

    <!-- =========================================================
         EXTRA OPTIONS DIALOG
    ========================================================== -->
    <div
        v-if="extraOptionsDialog.open"
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-[75] p-6"
        @click.self="closeExtraOptions"
    >
      <div
          class="w-full max-w-[620px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-7 py-6 bg-slate-900 text-white">
          <div class="flex items-center justify-between">
            <div>
              <div
                  class="text-sm font-bold uppercase tracking-widest text-slate-400"
              >
                Order
              </div>

              <h2 class="text-3xl font-black mt-1">
                Extra Options
              </h2>
            </div>

            <button
                @click="closeExtraOptions"
                class="w-12 h-12 rounded-xl bg-white/10 text-xl font-bold active:scale-95"
            >
              ×
            </button>
          </div>
        </div>

        <div class="p-7">
          <div class="grid grid-cols-2 gap-4">
            <button
                v-for="option in extraOptions"
                :key="option.id"
                @click="selectExtraOption(option)"
                :class="[
                'h-32 rounded-3xl border-2 transition-all active:scale-[0.97] flex flex-col items-center justify-center',
                extraOptionsState[option.id]
                  ? 'border-blue-500 bg-blue-50 text-blue-700'
                  : 'border-slate-200 bg-slate-50 hover:border-blue-400 hover:bg-blue-50'
              ]"
            >
              <div class="text-4xl mb-2">
                {{ option.icon }}
              </div>

              <div class="font-black text-lg">
                {{ option.name }}
              </div>

              <div class="text-xs text-slate-400 mt-1 text-center px-3">
                {{ option.description }}
              </div>

              <div
                  v-if="extraOptionsState[option.id]"
                  class="text-xs font-bold text-blue-600 mt-2"
              >
                ✓ Selected
              </div>
            </button>
          </div>

          <button
              @click="closeExtraOptions"
              class="w-full h-14 rounded-2xl bg-slate-900 text-white font-bold mt-5 active:scale-95"
          >
            Done
          </button>
        </div>
      </div>
    </div>

    <!-- =========================================================
         SEND TO TABLE DIALOG
    ========================================================== -->
    <div
        v-if="
        tableDialog.open &&
        tableDialog.step === 'main'
      "
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-[75] p-6"
    >
      <div
          class="w-full max-w-[620px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-7 py-6 bg-slate-900 text-white">
          <div class="flex items-center justify-between">
            <div>
              <div
                  class="text-sm font-bold uppercase tracking-widest text-slate-400"
              >
                Order
              </div>

              <h2 class="text-3xl font-black mt-1">
                Send To Table
              </h2>
            </div>

            <button
                @click="closeTableDialog"
                class="w-12 h-12 rounded-xl bg-white/10 text-xl font-bold active:scale-95"
            >
              ×
            </button>
          </div>
        </div>

        <div class="p-7">
          <!-- CURRENT TABLE -->
          <div
              v-if="tableDialog.tableNumber"
              class="rounded-3xl bg-indigo-50 border-2 border-indigo-100 p-5 mb-5"
          >
            <div
                class="text-xs uppercase tracking-widest text-indigo-400 font-bold"
            >
              Selected Table
            </div>

            <div
                class="flex items-center justify-between mt-2"
            >
              <div class="text-3xl font-black text-indigo-700">
                Table {{ tableDialog.tableNumber }}
              </div>

              <button
                  @click="openTableNumberDialog"
                  class="h-11 px-4 rounded-xl bg-white text-indigo-600 border border-indigo-100 font-bold active:scale-95"
              >
                Change
              </button>
            </div>
          </div>

          <!-- ADD TABLE -->
          <button
              @click="openTableNumberDialog"
              class="w-full h-28 rounded-3xl border-2 border-dashed border-indigo-300 bg-indigo-50 text-indigo-700 hover:bg-indigo-100 active:scale-[0.98] transition-all flex flex-col items-center justify-center"
          >
            <div class="text-4xl mb-2">
              🪑
            </div>

            <div class="font-black text-xl">
              Add Table
            </div>

            <div class="text-sm text-indigo-400 mt-1">
              Enter the table number
            </div>
          </button>

          <button
              @click="sendOrderToTable"
              :disabled="!tableDialog.tableNumber || !cart.length"
              :class="[
              'w-full h-14 rounded-2xl mt-4 font-bold text-lg active:scale-95 transition-all',
              !tableDialog.tableNumber || !cart.length
                ? 'bg-slate-200 text-slate-400 cursor-not-allowed'
                : 'bg-indigo-600 text-white shadow-lg shadow-indigo-200'
            ]"
          >
            Send Order To Table
          </button>

          <button
              @click="closeTableDialog"
              class="w-full h-14 rounded-2xl bg-slate-100 text-slate-700 font-bold mt-3 active:scale-95"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>

    <!-- =========================================================
         TABLE NUMBER DIALOG
    ========================================================== -->
    <div
        v-if="
        tableDialog.open &&
        tableDialog.step === 'number'
      "
        class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center z-[90] p-6"
        @click.self="closeTableNumberDialog"
    >
      <div
          class="w-full max-w-[470px] bg-white rounded-[2rem] shadow-2xl overflow-hidden"
      >
        <div class="px-7 py-6 bg-slate-900 text-white">
          <div class="flex items-center gap-4">
            <div
                class="w-14 h-14 rounded-2xl bg-white/10 flex items-center justify-center text-3xl"
            >
              🪑
            </div>

            <div>
              <div
                  class="text-sm font-bold uppercase tracking-widest text-slate-400"
              >
                Send To Table
              </div>

              <h2 class="text-2xl font-black mt-1">
                Enter Table Number
              </h2>
            </div>
          </div>
        </div>

        <div class="p-6">
          <!-- DISPLAY -->
          <div class="mb-5">
            <div
                class="h-24 rounded-2xl bg-slate-900 text-white px-5 flex items-center justify-center"
            >
              <span
                  class="text-5xl font-black tracking-tight"
              >
                {{ tableNumberDisplay }}
              </span>
            </div>
          </div>

          <!-- TABLE NUMPAD -->
          <div class="grid grid-cols-3 gap-3">
            <button
                v-for="key in tableNumpadKeys"
                :key="key"
                @click="pressTableKey(key)"
                :class="[
                'h-16 rounded-2xl font-black active:scale-95 transition-transform',
                key === 'RESET'
                  ? 'bg-red-50 text-red-500 border border-red-100 text-lg'
                  : key === 'BACK'
                    ? 'bg-slate-200 text-slate-700 text-2xl'
                    : 'bg-slate-100 text-slate-900 hover:bg-slate-200 text-2xl'
              ]"
            >
              {{
                key === 'RESET'
                    ? 'C'
                    : key === 'BACK'
                        ? '←'
                        : key
              }}
            </button>
          </div>

          <div class="grid grid-cols-2 gap-3 mt-5">
            <button
                @click="closeTableNumberDialog"
                class="h-14 rounded-2xl bg-slate-100 font-bold text-slate-700 active:scale-95"
            >
              Cancel
            </button>

            <button
                @click="confirmTableNumber"
                :disabled="!tableDialog.tableNumberInput"
                :class="[
                'h-14 rounded-2xl font-bold text-lg active:scale-95 transition-all',
                !tableDialog.tableNumberInput
                  ? 'bg-slate-200 text-slate-400'
                  : 'bg-indigo-600 text-white shadow-lg shadow-indigo-200'
              ]"
            >
              Add Table
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- TOAST -->
    <Transition name="toast">
      <div
          v-if="toast"
          class="fixed bottom-6 left-1/2 -translate-x-1/2 z-[100] px-6 py-3 rounded-2xl bg-slate-900 text-white font-bold shadow-2xl"
      >
        {{ toast }}
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { computed, reactive, ref, nextTick } from 'vue'

const ITEMS_PER_PAGE = 8

const categories = [
  {
    id: 1,
    name: 'Foods',
    icon: '🍔',
    groups: [
      {
        id: 11,
        name: 'Burgers',
        items: [
          { id: 111, name: 'Classic Burger', price: 7.5, icon: '🍔' },
          { id: 112, name: 'Cheese Burger', price: 8.5, icon: '🍔' },
          { id: 113, name: 'Double Burger', price: 10.5, icon: '🍔' },
          { id: 114, name: 'Chicken Burger', price: 8, icon: '🍗' },
          { id: 115, name: 'Bacon Burger', price: 9.5, icon: '🥓' },
          { id: 116, name: 'Veggie Burger', price: 8, icon: '🥬' },
          { id: 117, name: 'BBQ Burger', price: 9.5, icon: '🍔' },
          { id: 118, name: 'Spicy Burger', price: 9, icon: '🌶️' },
          { id: 119, name: 'Mushroom Burger', price: 9.5, icon: '🍄' },
          { id: 120, name: 'Mega Burger', price: 12, icon: '🍔' },
          { id: 1210, name: 'Crispy Burger', price: 9.5, icon: '🍗' },
          { id: 1211, name: 'Smoky Burger', price: 10, icon: '🥓' }
        ]
      },
      {
        id: 12,
        name: 'Pizza',
        items: [
          { id: 121, name: 'Margherita', price: 9, icon: '🍕' },
          { id: 122, name: 'Pepperoni', price: 10.5, icon: '🍕' },
          { id: 123, name: 'Four Cheese', price: 11, icon: '🧀' },
          { id: 124, name: 'Vegetable', price: 9.5, icon: '🥦' }
        ]
      },
      {
        id: 13,
        name: 'Snacks',
        items: [
          { id: 131, name: 'French Fries', price: 3.5, icon: '🍟' },
          { id: 132, name: 'Onion Rings', price: 4, icon: '🧅' },
          { id: 133, name: 'Chicken Nuggets', price: 5, icon: '🍗' },
          { id: 134, name: 'Nachos', price: 4.5, icon: '🌮' }
        ]
      }
    ]
  },
  {
    id: 2,
    name: 'Drinks',
    icon: '🥤',
    groups: [
      {
        id: 21,
        name: 'Sodas',
        items: [
          { id: 211, name: 'Cola', price: 2.5, icon: '🥤' },
          { id: 212, name: 'Orange Soda', price: 2.5, icon: '🧃' },
          { id: 213, name: 'Lemon Soda', price: 2.5, icon: '🍋' },
          { id: 214, name: 'Iced Tea', price: 2.8, icon: '🧋' },
          { id: 215, name: 'Ginger Ale', price: 2.7, icon: '🥤' },
          { id: 216, name: 'Root Beer', price: 2.7, icon: '🥤' },
          { id: 217, name: 'Tonic', price: 2.4, icon: '🥤' },
          { id: 218, name: 'Lemonade', price: 2.8, icon: '🍋' },
          { id: 219, name: 'Cola Zero', price: 2.5, icon: '🥤' }
        ]
      },
      {
        id: 22,
        name: 'Natural',
        items: [
          { id: 221, name: 'Mineral Water', price: 1.5, icon: '💧' },
          { id: 222, name: 'Still Water', price: 1.3, icon: '💧' },
          { id: 223, name: 'Orange Juice', price: 3.5, icon: '🍊' },
          { id: 224, name: 'Apple Juice', price: 3.2, icon: '🍎' }
        ]
      },
      {
        id: 23,
        name: 'Coffee',
        items: [
          { id: 231, name: 'Espresso', price: 2, icon: '☕' },
          { id: 232, name: 'Americano', price: 2.5, icon: '☕' },
          { id: 233, name: 'Cappuccino', price: 3.5, icon: '☕' },
          { id: 234, name: 'Latte', price: 3.8, icon: '☕' }
        ]
      }
    ]
  },
  {
    id: 3,
    name: 'Desserts',
    icon: '🍰',
    groups: [
      {
        id: 31,
        name: 'Cakes',
        items: [
          { id: 311, name: 'Chocolate Cake', price: 4.5, icon: '🍰' },
          { id: 312, name: 'Cheesecake', price: 4.8, icon: '🍰' },
          { id: 313, name: 'Carrot Cake', price: 4.2, icon: '🥕' }
        ]
      },
      {
        id: 32,
        name: 'Ice Cream',
        items: [
          { id: 321, name: 'Vanilla', price: 3, icon: '🍦' },
          { id: 322, name: 'Chocolate', price: 3, icon: '🍫' },
          { id: 323, name: 'Strawberry', price: 3.2, icon: '🍓' }
        ]
      }
    ]
  },
  {
    id: 4,
    name: 'Breakfast',
    icon: '🍳',
    groups: [
      {
        id: 41,
        name: 'Eggs',
        items: [
          { id: 411, name: 'Fried Eggs', price: 4.5, icon: '🍳' },
          { id: 412, name: 'Omelette', price: 5.5, icon: '🍳' },
          { id: 413, name: 'Eggs & Bacon', price: 6.5, icon: '🥓' }
        ]
      },
      {
        id: 42,
        name: 'Pastries',
        items: [
          { id: 421, name: 'Croissant', price: 2.5, icon: '🥐' },
          { id: 422, name: 'Muffin', price: 2.8, icon: '🧁' },
          { id: 423, name: 'Donut', price: 2.2, icon: '🍩' }
        ]
      }
    ]
  },
  {
    id: 5,
    name: 'Sides',
    icon: '🍟',
    groups: [
      {
        id: 51,
        name: 'Potatoes',
        items: [
          { id: 511, name: 'French Fries', price: 3.5, icon: '🍟' },
          { id: 512, name: 'Potato Wedges', price: 4, icon: '🥔' },
          { id: 513, name: 'Hash Browns', price: 3.8, icon: '🥔' }
        ]
      }
    ]
  },
  {
    id: 6,
    name: 'Other',
    icon: '📦',
    groups: [
      {
        id: 61,
        name: 'Extras',
        items: [
          { id: 611, name: 'Ketchup', price: 0.5, icon: '🍅' },
          { id: 612, name: 'Mayo', price: 0.5, icon: '🥫' },
          { id: 613, name: 'Extra Cheese', price: 1, icon: '🧀' },
          { id: 614, name: 'Sauce', price: 0.7, icon: '🥫' }
        ]
      }
    ]
  }
]

const partners = [
  {
    id: '1001',
    jmb: '4401234567890',
    name: 'Marković Trade d.o.o.',
    type: 'Company',
    address: 'Zmaja od Bosne 12',
    city: 'Sarajevo',
    phone: '+387 61 123 456',
    note: 'Regular customer'
  },
  {
    id: '1002',
    jmb: '4409876543210',
    name: 'Adria Market',
    type: 'Company',
    address: 'Titova 45',
    city: 'Sarajevo',
    phone: '+387 62 222 333',
    note: 'Wholesale'
  },
  {
    id: '1003',
    jmb: '4405556667778',
    name: 'Petar Petrović',
    type: 'Individual',
    address: 'Aleja Bosne Srebrene 22',
    city: 'Sarajevo',
    phone: '+387 63 555 666',
    note: 'VIP customer'
  },
  {
    id: '1004',
    jmb: '4401112223334',
    name: 'Euro Commerce',
    type: 'Company',
    address: 'Maršala Tita 18',
    city: 'Mostar',
    phone: '+387 61 444 555',
    note: 'Invoice required'
  },
  {
    id: '1005',
    jmb: '4402223334445',
    name: 'BH Catering',
    type: 'Company',
    address: 'Bulevar Meše Selimovića 7',
    city: 'Sarajevo',
    phone: '+387 62 777 888',
    note: 'Catering partner'
  },
  {
    id: '1006',
    jmb: '4403334445556',
    name: 'Amar Hadžić',
    type: 'Individual',
    address: 'Ferhadija 31',
    city: 'Sarajevo',
    phone: '+387 60 111 222',
    note: ''
  },
  {
    id: '1007',
    jmb: '4404445556667',
    name: 'Herceg Trade',
    type: 'Company',
    address: 'Kralja Petra 8',
    city: 'Banja Luka',
    phone: '+387 65 333 444',
    note: 'Business account'
  },
  {
    id: '1008',
    jmb: '4406667778889',
    name: 'Neretva Foods',
    type: 'Company',
    address: 'Kneza Mihajla 16',
    city: 'Mostar',
    phone: '+387 63 999 000',
    note: 'Food supplier'
  }
]

const paymentMethods = [
  {
    id: 'cash',
    name: 'Cash',
    icon: '💵',
    description: 'Pay with cash'
  },
  {
    id: 'card',
    name: 'Card',
    icon: '💳',
    description: 'Debit / credit card'
  },
  {
    id: 'contactless',
    name: 'Contactless',
    icon: '📱',
    description: 'NFC / mobile'
  },
  {
    id: 'other',
    name: 'Other',
    icon: '🧾',
    description: 'Other payment'
  }
]

const extraOptions = [
  {
    id: 'note',
    name: 'Order Note',
    icon: '📝',
    description: 'Add a note to the order'
  },
  {
    id: 'priority',
    name: 'Priority',
    icon: '⚡',
    description: 'Mark order as priority'
  },
  {
    id: 'takeaway',
    name: 'Takeaway',
    icon: '🥡',
    description: 'Mark order as takeaway'
  },
  {
    id: 'delivery',
    name: 'Delivery',
    icon: '🚚',
    description: 'Mark order for delivery'
  },
  {
    id: 'receipt',
    name: 'Print Receipt',
    icon: '🧾',
    description: 'Print a receipt'
  },
  {
    id: 'customer',
    name: 'Customer Copy',
    icon: '👤',
    description: 'Print customer copy'
  }
]

const numpadKeys = [
  '7', '8', '9',
  '4', '5', '6',
  '1', '2', '3',
  '0', '.', 'RESET'
]

const paymentNumpadKeys = [
  '7', '8', '9',
  '4', '5', '6',
  '1', '2', '3',
  '0', '.', 'RESET',
  'EXACT'
]

const tableNumpadKeys = [
  '1', '2', '3',
  '4', '5', '6',
  '7', '8', '9',
  'RESET', '0', 'BACK'
]

const partnerKeyboardRows = [
  ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0'],
  ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P'],
  ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L'],
  ['Z', 'X', 'C', 'V', 'B', 'N', 'M']
]

const selectedCategory = ref(null)
const selectedGroup = ref(null)
const currentPage = ref(1)

const cart = ref([])
const selectedPartner = ref(null)

const partnerScreen = ref(false)
const partnerSearch = ref('')
const partnerKeyboardOpen = ref(false)
const partnerSearchInput = ref(null)

const toast = ref('')

const dialog = reactive({
  open: false,
  item: null,
  amount: 1,
  discount: ''
})

const paymentDialog = reactive({
  open: false,
  step: 'method',
  method: null,
  amountPaid: ''
})

const extraOptionsDialog = reactive({
  open: false
})

const extraOptionsState = reactive({
  note: false,
  priority: false,
  takeaway: false,
  delivery: false,
  receipt: false,
  customer: false
})

const tableDialog = reactive({
  open: false,
  step: 'main',
  tableNumber: '',
  tableNumberInput: ''
})

let toastTimer

const filteredPartners = computed(() => {
  const search = partnerSearch.value.trim().toLowerCase()

  if (!search) {
    return partners
  }

  return partners.filter(partner => {
    return [
      partner.id,
      partner.jmb,
      partner.name,
      partner.type,
      partner.address,
      partner.city,
      partner.phone,
      partner.note
    ].some(value =>
        String(value || '')
            .toLowerCase()
            .includes(search)
    )
  })
})

const openPartnerScreen = () => {
  partnerSearch.value = ''
  partnerKeyboardOpen.value = false
  partnerScreen.value = true
}

const closePartnerScreen = () => {
  partnerSearch.value = ''
  partnerKeyboardOpen.value = false
  partnerScreen.value = false
}

const openPartnerKeyboard = async () => {
  partnerKeyboardOpen.value = true

  await nextTick()

  partnerSearchInput.value?.focus()
}

const closePartnerKeyboard = () => {
  partnerKeyboardOpen.value = false
}

const pressPartnerKey = key => {
  partnerSearch.value += key
}

const partnerBackspace = () => {
  partnerSearch.value =
      partnerSearch.value.slice(0, -1)
}

const partnerClearSearch = () => {
  partnerSearch.value = ''
}

const selectPartner = partner => {
  selectedPartner.value = partner
  partnerSearch.value = ''
  partnerKeyboardOpen.value = false
  partnerScreen.value = false

  showToast(
      `Partner selected · ${partner.name}`
  )
}

const removePartner = () => {
  if (!selectedPartner.value) return

  const name = selectedPartner.value.name

  selectedPartner.value = null

  showToast(
      `Partner removed · ${name}`
  )
}

const partnerButtonAction = () => {
  if (selectedPartner.value) {
    removePartner()
  } else {
    openPartnerScreen()
  }
}

const totalPages = computed(() => {
  if (!selectedGroup.value) return 0

  return Math.ceil(
      selectedGroup.value.items.length /
      ITEMS_PER_PAGE
  )
})

const paginatedItems = computed(() => {
  if (!selectedGroup.value) return []

  const start =
      (currentPage.value - 1) *
      ITEMS_PER_PAGE

  return selectedGroup.value.items.slice(
      start,
      start + ITEMS_PER_PAGE
  )
})

const resetPagination = () => {
  currentPage.value = 1
}

const goToPage = page => {
  if (
      page < 1 ||
      page > totalPages.value
  ) {
    return
  }

  currentPage.value = page
}

const previousPage = () => {
  if (currentPage.value > 1) {
    currentPage.value--
  }
}

const nextPage = () => {
  if (
      currentPage.value <
      totalPages.value
  ) {
    currentPage.value++
  }
}

const selectCategory = category => {
  selectedCategory.value = category
  selectedGroup.value = category.groups[0]
  resetPagination()
}

const selectGroup = group => {
  selectedGroup.value = group
  resetPagination()
}

const formatMoney = value => {
  return `€${Number(value || 0).toFixed(2)}`
}

const makeKey = (
    item,
    discount = 0
) => {
  return `${item.id}-${discount}`
}

const addItem = item => {
  const key = makeKey(item, 0)

  const existing = cart.value.find(
      line => line.key === key
  )

  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({
      key,
      id: item.id,
      name: item.name,
      icon: item.icon,
      price: item.price,
      quantity: 1,
      discount: 0
    })
  }

  showToast(
      `${item.name} added`
  )
}

const openItemDialog = item => {
  dialog.open = true
  dialog.item = item
  dialog.amount = 1
  dialog.discount = ''
}

const closeDialog = () => {
  dialog.open = false
  dialog.item = null
  dialog.discount = ''
}

const pressDiscountKey = key => {
  if (key === 'RESET') {
    resetDiscount()
    return
  }

  if (key === '.') {
    if (dialog.discount.includes('.')) {
      return
    }

    dialog.discount =
        dialog.discount
            ? `${dialog.discount}.`
            : '0.'

    return
  }

  const current =
      dialog.discount || ''

  if (current === '0') {
    dialog.discount = key
    return
  }

  if (current.includes('.')) {
    const decimalPart =
        current.split('.')[1]

    if (decimalPart.length >= 2) {
      return
    }
  }

  const nextValue =
      `${current}${key}`

  if (Number(nextValue) > 100) {
    dialog.discount = '100'
    return
  }

  dialog.discount = nextValue
}

const resetDiscount = () => {
  dialog.discount = ''
}

const dialogDiscount = computed(() => {
  const value = Number(dialog.discount)

  if (Number.isNaN(value)) {
    return 0
  }

  return Math.min(
      100,
      Math.max(0, value)
  )
})

const discountDisplay = computed(() => {
  return dialog.discount === ''
      ? '0'
      : dialog.discount
})

const dialogGross = computed(() => {
  if (!dialog.item) return 0

  return (
      dialog.item.price *
      Math.max(
          1,
          Number(dialog.amount) || 1
      )
  )
})

const dialogDiscountAmount =
    computed(() => {
      return (
          dialogGross.value *
          (dialogDiscount.value / 100)
      )
    })

const dialogPreview = computed(() => {
  return (
      dialogGross.value -
      dialogDiscountAmount.value
  )
})

const confirmDialog = () => {
  if (!dialog.item) return

  const amount = Math.max(
      1,
      Number(dialog.amount) || 1
  )

  const discount =
      dialogDiscount.value

  const key = makeKey(
      dialog.item,
      discount
  )

  const existing = cart.value.find(
      line => line.key === key
  )

  if (existing) {
    existing.quantity += amount
  } else {
    cart.value.push({
      key,
      id: dialog.item.id,
      name: dialog.item.name,
      icon: dialog.item.icon,
      price: dialog.item.price,
      quantity: amount,
      discount
    })
  }

  showToast(
      `${amount} × ${dialog.item.name} added`
  )

  closeDialog()
}

const changeQuantity = (
    line,
    amount
) => {
  line.quantity += amount

  if (line.quantity <= 0) {
    removeLine(line)
  }
}

const removeLine = line => {
  cart.value =
      cart.value.filter(
          item =>
              item.key !== line.key
      )
}

const lineTotal = line => {
  const gross =
      line.price *
      line.quantity

  return (
      gross *
      (1 - line.discount / 100)
  )
}

const subtotal = computed(() =>
    cart.value.reduce(
        (sum, line) =>
            sum +
            line.price *
            line.quantity,
        0
    )
)

const total = computed(() =>
    cart.value.reduce(
        (sum, line) =>
            sum + lineTotal(line),
        0
    )
)

const totalDiscount = computed(
    () =>
        subtotal.value -
        total.value
)

const cancelOrder = () => {
  if (
      !cart.value.length &&
      !selectedPartner.value
  ) {
    return
  }

  cart.value = []
  selectedPartner.value = null

  closeDialog()
  closePaymentDialog()
  closeExtraOptions()
  closeTableDialog()

  showToast(
      'Order cancelled'
  )
}

const clearCart = () => {
  if (!cart.value.length) return

  cart.value = []

  showToast(
      'Order cleared'
  )
}

/* =========================================================
   PAYMENT
========================================================= */

const openPaymentDialog = () => {
  if (!cart.value.length) return

  paymentDialog.open = true
  paymentDialog.step = 'method'
  paymentDialog.method = null
  paymentDialog.amountPaid = ''
}

const closePaymentDialog = () => {
  paymentDialog.open = false
  paymentDialog.step = 'method'
  paymentDialog.method = null
  paymentDialog.amountPaid = ''
}

const selectPaymentMethod = method => {
  paymentDialog.method = method
  paymentDialog.amountPaid = ''
  paymentDialog.step = 'amount'
}

const amountPaidValue = computed(() => {
  const value = Number(
      paymentDialog.amountPaid
  )

  return Number.isFinite(value)
      ? value
      : 0
})

const amountOwed = computed(() => {
  return Math.max(
      0,
      total.value -
      amountPaidValue.value
  )
})

const amountOwedToCustomer =
    computed(() => {
      return Math.max(
          0,
          amountPaidValue.value -
          total.value
      )
    })

const amountOwedDisplay =
    computed(() => {
      if (
          amountOwedToCustomer.value >
          0
      ) {
        return amountOwedToCustomer.value
      }

      return amountOwed.value
    })

const paidDisplay = computed(() => {
  return paymentDialog.amountPaid === ''
      ? '0.00'
      : paymentDialog.amountPaid
})

const resetPaymentAmount = () => {
  paymentDialog.amountPaid = ''
}

const pressPaymentKey = key => {
  if (key === 'EXACT') {
    paymentDialog.amountPaid =
        total.value.toFixed(2)

    return
  }

  if (key === 'RESET') {
    resetPaymentAmount()
    return
  }

  if (key === '.') {
    if (
        paymentDialog.amountPaid.includes(
            '.'
        )
    ) {
      return
    }

    paymentDialog.amountPaid =
        paymentDialog.amountPaid
            ? `${paymentDialog.amountPaid}.`
            : '0.'

    return
  }

  const current =
      paymentDialog.amountPaid || ''

  if (current === '0') {
    paymentDialog.amountPaid = key
    return
  }

  if (current.includes('.')) {
    const decimalPart =
        current.split('.')[1]

    if (decimalPart.length >= 2) {
      return
    }
  }

  paymentDialog.amountPaid =
      `${current}${key}`
}

const completePayment = () => {
  if (amountOwed.value > 0) {
    showToast(
        `Still owed ${formatMoney(
            amountOwed.value
        )}`
    )

    return
  }

  const owedToCustomer =
      amountOwedToCustomer.value

  cart.value = []
  selectedPartner.value = null

  closePaymentDialog()

  if (owedToCustomer > 0) {
    showToast(
        `Payment complete · Return ${formatMoney(
            owedToCustomer
        )}`
    )
  } else {
    showToast(
        'Payment complete'
    )
  }
}

/* =========================================================
   EXTRA OPTIONS
========================================================= */

const openExtraOptions = () => {
  extraOptionsDialog.open = true
}

const closeExtraOptions = () => {
  extraOptionsDialog.open = false
}

const selectExtraOption = option => {
  extraOptionsState[option.id] =
      !extraOptionsState[option.id]

  const enabled =
      extraOptionsState[option.id]

  showToast(
      `${option.name} ${
          enabled ? 'enabled' : 'disabled'
      }`
  )
}

/* =========================================================
   SEND TO TABLE
========================================================= */

const openTableDialog = () => {
  if (!cart.value.length) {
    showToast(
        'Add items before sending to a table'
    )

    return
  }

  tableDialog.open = true
  tableDialog.step = 'main'
}

const closeTableDialog = () => {
  tableDialog.open = false
  tableDialog.step = 'main'
  tableDialog.tableNumberInput = ''
}

const openTableNumberDialog = () => {
  tableDialog.tableNumberInput =
      tableDialog.tableNumber || ''

  tableDialog.step = 'number'
}

const closeTableNumberDialog = () => {
  tableDialog.tableNumberInput = ''
  tableDialog.step = 'main'
}

const tableNumberDisplay = computed(() => {
  return tableDialog.tableNumberInput || '0'
})

const pressTableKey = key => {
  if (key === 'RESET') {
    tableDialog.tableNumberInput = ''
    return
  }

  if (key === 'BACK') {
    tableDialog.tableNumberInput =
        tableDialog.tableNumberInput.slice(
            0,
            -1
        )

    return
  }

  if (
      tableDialog.tableNumberInput.length >=
      3
  ) {
    return
  }

  if (
      tableDialog.tableNumberInput === '0'
  ) {
    tableDialog.tableNumberInput = key
    return
  }

  tableDialog.tableNumberInput += key
}

const confirmTableNumber = () => {
  if (
      !tableDialog.tableNumberInput
  ) {
    return
  }

  tableDialog.tableNumber =
      tableDialog.tableNumberInput

  tableDialog.tableNumberInput = ''
  tableDialog.step = 'main'

  showToast(
      `Table ${tableDialog.tableNumber} selected`
  )
}

const sendOrderToTable = () => {
  if (!tableDialog.tableNumber) {
    showToast(
        'Select a table first'
    )

    return
  }

  if (!cart.value.length) {
    showToast(
        'Order has no items'
    )

    return
  }

  const table =
      tableDialog.tableNumber

  cart.value = []

  selectedPartner.value = null

  closeTableDialog()

  showToast(
      `Order sent to Table ${table}`
  )
}

/* =========================================================
   TOAST
========================================================= */

const showToast = message => {
  toast.value = message

  clearTimeout(toastTimer)

  toastTimer = setTimeout(() => {
    toast.value = ''
  }, 1800)
}
</script>

<style scoped>
.toast-enter-active,
.toast-leave-active {
  transition: all 0.2s ease;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translate(-50%, 15px);
}

.keyboard-enter-active,
.keyboard-leave-active {
  transition:
      transform 0.2s ease,
      opacity 0.2s ease;
}

.keyboard-enter-from,
.keyboard-leave-to {
  transform: translateY(100%);
  opacity: 0;
}

button {
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;
}

input {
  -webkit-user-select: none;
  user-select: none;
}
</style>