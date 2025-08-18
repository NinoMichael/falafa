<template>
    <div>
        <div class="grid grid-cols-3 gap-4 items-center">
            <div class="col-span-2">
                <img 
                    :src="props.estate?.cover_image"
                    class="rounded-lg" 
                >
            </div>

            <div class="col-span-1 grid gap-4">
                <img 
                    :src="propertyImage"
                    class="rounded-lg" 
                >
                <img 
                    :src="propertyImage"
                    class="rounded-lg" 
                >
            </div>
        </div>

        <div class="mt-4 flex justify-between items-center">
            <div>
                <p class="text-lg font-bold">
                    {{ props.estate?.title }}
                </p>
                <p class="mt-1">
                    <i class="pi pi-map-marker mr-2"/>
                    <span class="text-nowrap">
                        {{ props.estate?.city?.name }}, {{ props.estate?.city?.region }}
                    </span>
                </p>
            </div>

            <div>
                <p class="text-lg font-semibold">
                    {{ props.estate?.sell_price }} Ar
                </p>
            </div>
        </div>

        <div class="mt-4">
            <Tabs value="overview">
                <TabList
                    :pt="{
                        activeBar: { class: 'border-b border-secondary rounded-md' }
                    }"
                >
                    <Tab 
                        value="overview"
                        class="!w-40 !text-secondary"
                    >
                        Aperçu
                    </Tab>
                    <Tab 
                        value="review"
                        class="!w-40 !text-secondary"
                    >
                        Avis
                    </Tab>
                </TabList>

                <TabPanels>
                    <TabPanel value="overview">
                        <p>
                            {{ props.estate?.description }}
                        </p>
                        
                        <div class="mt-8 flex flex-wrap items-center gap-4">
                            <Chip
                                :label="`${props.estate?.area} m²`"
                                class="!bg-primary !text-white !text-xs"
                            />
                            <Chip
                                v-if="props.estate?.field"
                                :label="typeField[props.estate?.field.type]"
                                class="!bg-primary !text-white !text-xs"
                            />
                            <Chip
                                v-if="props.estate?.field && props.estate?.field?.is_fenced"
                                label="Cloturé"
                                class="!bg-primary !text-white !text-xs"
                            />
                            <Chip
                                v-if="props.estate?.field && props.estate?.field?.road_access"
                                label="Accès route"
                                class="!bg-primary !text-white !text-xs"
                            />
                            <Chip
                                v-if="props.estate?.water" 
                                label="Eau"
                                class="!bg-primary !text-white !text-xs"
                            />
                            <Chip
                                v-if="props.estate?.electricity" 
                                label="Électricité"
                                class="!bg-primary !text-white !text-xs"
                            />
                        </div>
                    </TabPanel>
                    <TabPanel value="review">
                        <div>
                            <p class="mt-10 text-center text-black/40">
                                Aucun avis laissé pour le moment
                            </p>

                            <Button
                                label="Laisser un avis" 
                                class="!flex !justify-center !items-center !mx-auto !mt-8 !bg-primary !px-8"
                            />
                        </div>
                    </TabPanel>
                </TabPanels>
            </Tabs>
        </div>
    </div>
</template>

<script lang="ts" setup>
import type { Estate } from '../../lib/types';
import { typeField } from '../../lib/constants';

import Tabs from 'primevue/tabs';
import TabList from 'primevue/tablist';
import Tab from 'primevue/tab';
import TabPanels from 'primevue/tabpanels';
import TabPanel from 'primevue/tabpanel';
import Chip from 'primevue/chip';
import Button from 'primevue/button';

import propertyImage from '../../assets/images/example-property.jpg';

const props = defineProps<{
    showDetail: boolean;
    estate: Estate;
}>();
</script>