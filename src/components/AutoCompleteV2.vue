<template>
  <div class="relative w-full" ref="containerRef">
    <IconField>
      <MultiSelect v-if="multiple" :options="items" :defaultValue="selectedList" optionLabel="name" filter placeholder="Chọn sản phẩm" class="w-full" display="chip"
        @filter="e => handleInput(e.value)" @change="e => selectItem(e.value)"
        @show="bindScrollMultiSelect"/>
      <InputText v-else v-model="selectedLabel" :placeholder="placeholder" class="w-full" 
        @input="e => handleInput(e.target.value)" />
      <InputIcon class="pi pi-search pl-3 border-l border-gray-300 group transition-all cursor-pointer"
        v-if="!isSelected || multiple" @click="showPopupTable"/>
      <InputIcon class="pi pi-times" v-if="isSelected && !multiple" @click="handleClear" />
    </IconField>

    <div v-show="showDropdown" ref="singleselectListRef"
      class="absolute z-10 w-full mt-1 bg-white border border-gray-200 rounded-md shadow max-h-48 overflow-y-auto"
      @scroll="handleInfiniteScroll">

      <div class="sticky top-0 bg-white z-10 border-b px-4 py-2 text-sm font-medium text-gray-700">
        {{ header }}
      </div>

      <div v-for="item in items" :key="item.id" @click="selectItem(item)"
        class="cursor-pointer px-4 py-2 hover:bg-gray-100 text-sm">
        {{ item.name }}
      </div>

      <div v-if="isLoadingAutocomplete" class="py-2 text-center text-gray-400 text-sm">Đang tải...</div>
      <div v-if="noMore" class="py-2 text-center text-gray-400 text-sm">Đã tải hết</div>

      <div v-if="canAddNew" class="sticky bottom-0 bg-white z-10 border-t px-4 py-2 text-xs text-gray-500">
        <Button :label="footerButton" @click="showDropdownFooter = true" icon="pi pi-plus" class="custom-btn" />
      </div>
    </div>
    <Dialog v-model:visible="showDropdownFooter" modal :header="footerButton" :style="{ width: '850px' }">
      <slot></slot>
    </Dialog>
    <Dialog v-model:visible="isShowPopupTable" modal :header="headerPopupTable" :style="{ width: '850px' }" :closable="true">
      <div class="mb-3">
        <InputText v-model="dataTableQuery" placeholder="Nhập từ khóa..." @input="e => handleInput(e.target.value)"
          class="w-full mb-3" />
        <DataTable :value="dataTableItems" selectionMode="multiple" dataKey="id" class="w-full"
          :metaKeySelection="false" :selection="temporaryDataTableSelection" @update:selection="updateDataTableRowSelect"
          scrollable>
          <Column selectionMode="multiple" headerStyle="width: 3rem"></Column>
          <Column field="name" header="Tên sản phẩm"></Column>
          <Column field="description" header="Mô tả"></Column>
          <Column field="lifecycleStatus" header="Trạng thái">
            <template #body="{ data }">
                <div class="flex-1 "> {{ data.lifecycleStatus }}</div>
            </template>
          </Column>
          <Column field="validFor.startDateTime" header="Ngày bắt đầu">
            <template #body="{ data }">
                <div class="text-center w-full">
                    {{ formatDateToVN(data.validFor?.startDateTime) }}
                </div>
            </template>
          </Column>
        </DataTable>
        <PaginatorV2 class="mt-4" @page="({ page }) => onPageChange(page)" @rows-per-page-change="onRowsPerPageChange"
            :first="currentPage * rowsPerPage" v-model:rows="rowsPerPage" :total-records="totalRecords">
        </PaginatorV2>
      </div>
      <template #footer>
          <div class="flex justify-end gap-2 pt-2 ">
              <Button label="Hủy" severity="secondary" class="px-4 py-2 text-sm rounded-md w-[80px]" @click="isShowPopupTable.value = false" />
              <Button label="Xác nhận" iconPos="left"
                  class="flex items-center justify-center gap-2  text-sm rounded-md text-white bg-blue-500 border-blue-500 hover:bg-blue-600 min-w-[100px]"
                  :disabled="!selectedList && !selectedList.length" @click="confirmDataTableSelection" />
          </div>
      </template>
      <Loading :loading="isLoadingPaginator" />
    </Dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, defineEmits, defineProps, watch } from 'vue'
import { InputText, IconField, InputIcon, Button, Dialog, DataTable } from 'primevue'
import debounce from 'lodash/debounce'
import { useAutoCompleteV2 } from '@/composables/useAutoCompleteV2'
import { formatDateToVN } from '@/utils/format';
import PaginatorV2 from '@/components/PaginatorV2.vue';

const emit = defineEmits(['handle-select', 'handle-clear'])
const props = defineProps({
  canAddNew: Boolean,
  multiple: {
    type: Boolean,
    default: false,
  },
  selectedList: {
    type: Object,
    default: []
  },
  header: {
    type: String,
    default: ""
  },
  footerButton: {
    type: String,
    default: ""
  },
  headerPopupTable: {
    type: String,
    default: "Thêm mới"
  },
  placeholder: {
    type: String,
    default: ""
  },
  fetchData: {
    type: Function,
    default: () => {}
  }
})


const showDropdownFooter = ref(false);
const selectedLabel = ref('')
const showDropdown = ref(false)
const page = ref(0)
const pageSize = 10
const singleselectListRef = ref(null)
const containerRef = ref(null)
const isSelected = ref(false);
const selectedItem = ref();
const dataTableQuery = ref('')

const {
    items,
    isLoadingAutocomplete,
    noMore,
    totalItems,
    selectedData,
    getSuggestionList,
    // handleSelect,
    // handleShow,
    dataTableItems,
    totalRecords,
    currentPage,
    rowsPerPage,
    onPageChange,
    onRowsPerPageChange,
    isLoadingPaginator,
    getDataTableList
} = useAutoCompleteV2(props.fetchData, dataTableQuery.value);

watch(selectedItem, (newVal) => {
  if (newVal) {
    isSelected.value = true;
    selectedLabel.value = newVal.name;
  }
});
const handleInput = debounce(async newValue => {
  selectedLabel.value = newValue
  showDropdown.value = true
  page.value = 0

  await getSuggestionList({
    keyword: newValue,
    page: page.value,
    pageSize
  })
}, 500)
const multiselectListContainerEl = ref(null);
const multiselectInputEl = ref(null);
const bindScrollMultiSelect = () => {
  setTimeout(() => {
    multiselectListContainerEl.value = document.querySelector(".p-multiselect-list-container");
    multiselectInputEl.value = document.querySelector(".p-multiselect-filter");
    if (multiselectListContainerEl.value) {
      multiselectListContainerEl.value.addEventListener("scroll", handleInfiniteScroll);
    }
  }, 0);
}

const  handleInfiniteScroll = async () => {
  const el = props.multiple ? multiselectListContainerEl.value : singleselectListRef.value
  if (!el || props.isLoadingAutocomplete || props.noMore) return
  const threshold = 20
  let keyword = props.multiple ? multiselectInputEl.value.value : selectedLabel.value
  if (el.scrollTop + el.clientHeight >= el.scrollHeight - threshold) {
    page.value++
    await getSuggestionList({
      keyword: keyword,
      page: page.value,
      pageSize
    })
  }
}

const selectItem = (item) => {
  if (props.multiple) {
    selectedLabel.value = ""
  } else {
    selectedLabel.value = item.name
    showDropdown.value = false
    isSelected.value = true;
  }
  emit('handle-select', item)
}
const handleClear = () => {
  emit('handle-clear')
  selectedLabel.value = null
  isSelected.value = false
}
const handleClickOutside = (event) => {
  if (containerRef.value && !containerRef.value.contains(event.target)) {
    showDropdown.value = false
  }
}

const isShowPopupTable = ref(false);
const temporaryDataTableSelection = ref([])

const showPopupTable = async () => {
  await getDataTableList()
  isShowPopupTable.value = true;
  temporaryDataTableSelection.value = props.selectedList
}

const updateDataTableRowSelect = (selectedItems) => {
  temporaryDataTableSelection.value = selectedItems
}

const confirmDataTableSelection = () => {
  emit('handle-select', temporaryDataTableSelection.value)
  isShowPopupTable.value = false;
}

onMounted(async () => {
  await getSuggestionList({keyword: "", page: 0, pageSize: 10})
  window.addEventListener('click', handleClickOutside)
})

onBeforeUnmount(() => {
  multiselectListContainerEl.value?.removeEventListener("scroll", handleInfiniteScroll);
  window.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.p-button:focus {
  box-shadow: none !important;
}

.custom-btn {
  @apply flex items-center justify-start gap-2 px-4 py-2 text-sm text-gray-800 border-b-blue-500 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500 bg-white w-full;
}

:deep(.p-multiselect-dropdown) {
  display: none;
}
</style>
