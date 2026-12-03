<template>
    <bk-select
        :value="selectedId"
        :disabled="disabled"
        :placeholder="placeholder"
        :empty-text="emptyText"
        searchable
        :remote-method="search"
        @change="choose"
        @clear="$emit('clear')"
        @toggle="toggle"
    >
        <bk-option
            v-for="option in displayedOptions"
            :key="String(option.id)"
            :id="String(option.id)"
            :name="option.label || option.name"
        />
        <button
            v-if="hasMore || failed"
            slot="extension"
            type="button"
            class="page-action"
            :disabled="loading"
            @mousedown.prevent
            @click.stop="loadNext"
        >{{ loading ? '加载中…' : failed ? '重试' : '加载更多' }}</button>
    </bk-select>
</template>

<script>
    export default {
        name: 'ScaSearchSelect',
        props: {
            value: { type: [String, Number], default: '' },
            savedName: { type: String, default: '' },
            placeholder: String,
            disabled: Boolean,
            loadPage: { type: Function, required: true },
            lookupSavedLabel: Boolean
        },
        data() {
            return {
                open: false,
                keyword: '',
                page: 0,
                options: [],
                selectedOption: null,
                hasMore: false,
                loading: false,
                failed: false,
                queryVersion: 0
            }
        },
        computed: {
            selectedId() {
                return this.value == null ? '' : String(this.value)
            },
            displayedOptions() {
                // bk-select 通过已注册的选项回显。关闭时补上已保存项，打开后只显示查询结果。
                if (this.open || !this.selectedId || this.findOption(this.options)) return this.options
                const saved = this.selectedOption || { id: this.value, name: this.savedName || this.selectedId }
                return [saved, ...this.options]
            },
            emptyText() {
                if (this.loading) return '正在加载…'
                if (this.failed) return '加载失败'
                return this.keyword ? '无匹配数据' : '暂无数据'
            }
        },
        watch: {
            selectedId: { immediate: true, handler: 'restoreSelection' }
        },
        methods: {
            findOption(options, id = this.selectedId) {
                return options.find(option => String(option.id) === id)
            },
            async restoreSelection(id) {
                if (this.selectedOption && String(this.selectedOption.id) === id) return
                this.selectedOption = this.findOption(this.options, id) || null
                if (this.selectedOption || !id || (this.savedName && !this.lookupSavedLabel)) return
                // 优先用保存的名称缩小范围。早期配置只有 ID 时，从分页列表中找回标签。
                try {
                    let page = 1
                    while (true) {
                        const result = await this.loadPage(this.savedName, page)
                        if (this._isDestroyed || this.selectedId !== id) return
                        const match = this.findOption(result.options, id)
                        if (match) {
                            this.selectedOption = match
                            return
                        }
                        if (!result.hasMore) return
                        page++
                    }
                } catch (error) {
                    console.warn('恢复选项标签失败', error.message)
                }
            },
            choose(id) {
                if (id === this.selectedId) return
                const option = this.findOption(this.options, id)
                if (option) {
                    this.selectedOption = option
                    this.$emit('select', option)
                }
            },
            toggle(open) {
                this.open = open
                if (open) this.search('')
                else this.$emit('blur')
            },
            search(value) {
                if (!this.open || this.disabled || this._isDestroyed) return
                const keyword = (value || '').trim()
                if (keyword === this.keyword && (this.loading || this.page > 0)) return
                this.queryVersion++
                this.keyword = keyword
                this.page = 0
                this.options = []
                this.hasMore = false
                this.loading = false
                return this.loadNext()
            },
            async loadNext() {
                if (this.loading || this.disabled || !this.open || (this.page && !this.hasMore)) return
                const version = this.queryVersion
                const nextPage = this.page + 1
                this.loading = true
                this.failed = false
                try {
                    const result = await this.loadPage(this.keyword, nextPage)
                    if (this._isDestroyed || version !== this.queryVersion) return
                    const byId = new Map(this.options.map(option => [String(option.id), option]))
                    result.options.forEach(option => byId.set(String(option.id), option))
                    this.options = Array.from(byId.values())
                    this.selectedOption = this.findOption(this.options) || this.selectedOption
                    this.page = nextPage
                    this.hasMore = result.hasMore
                } catch (error) {
                    if (!this._isDestroyed && version === this.queryVersion) this.failed = true
                } finally {
                    if (!this._isDestroyed && version === this.queryVersion) this.loading = false
                }
            }
        }
    }
</script>

<style scoped>
    .page-action {
        width: 100%;
        border: 0;
        background: transparent;
        color: #3a84ff;
        cursor: pointer;
        line-height: 32px;
    }
    .page-action:disabled { color: #979ba5; cursor: default; }
</style>
