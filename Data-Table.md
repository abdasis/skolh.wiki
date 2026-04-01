# Data Table

Untuk menampilkan datatable kompleks (sortable, filterable, paginated), **wajib** menggunakan `DataTable` dari `resources/js/components/data-table/data-table.tsx`.

## Import

```ts
import { DataTable, DataTableColumnHeader, DataTableRowActions } from '@/components/data-table';
import type { RowAction } from '@/components/data-table';
import type { ColumnDef } from '@tanstack/react-table';
```

---

## Penggunaan Dasar

```tsx
<DataTable
    columns={columns}
    data={items}
    title="Daftar Artikel"
    description="Semua artikel yang terdaftar di sistem"
/>
```

**Props:**

| Prop | Type | Default | Keterangan |
|------|------|---------|------------|
| `columns` | `ColumnDef<TData>[]` | — | Definisi kolom (wajib) |
| `data` | `TData[]` | — | Data yang ditampilkan (wajib) |
| `title` | `string` | — | Judul di atas tabel |
| `description` | `string` | — | Deskripsi di bawah judul |
| `mode` | `'client' \| 'server'` | `'client'` | Mode pemrosesan filter/sort |
| `totalRows` | `number` | — | Total baris untuk server-mode pagination |
| `onStateChange` | `(state: DataTableState) => void` | — | Callback saat filter/sort/page berubah (server mode) |
| `isLoading` | `boolean` | `false` | Tampilkan skeleton loading |
| `searchPlaceholder` | `string` | `'Cari...'` | Placeholder kolom search |

---

## Mendefinisikan Kolom

Kolom didefinisikan menggunakan `ColumnDef` dari TanStack Table. Gunakan `DataTableColumnHeader` untuk header yang bisa disorting dan dipin.

```tsx
import type { ColumnDef } from '@tanstack/react-table';
import { DataTableColumnHeader, DataTableRowActions } from '@/components/data-table';
import type { RowAction } from '@/components/data-table';
import type { Article } from '@/types';

interface ColumnOptions {
    onDelete: (item: Article) => void;
    onEdit: (item: Article) => void;
}

export const articleColumns = ({ onDelete, onEdit }: ColumnOptions): ColumnDef<Article>[] => [
    {
        accessorKey: 'title',
        header: ({ column }) => (
            <DataTableColumnHeader column={column} title="Judul" />
        ),
    },
    {
        accessorKey: 'status',
        header: ({ column }) => (
            <DataTableColumnHeader column={column} title="Status" />
        ),
        cell: ({ row }) => (
            <Badge variant={row.original.status === 'published' ? 'default' : 'secondary'}>
                {row.original.status}
            </Badge>
        ),
        meta: {
            filterVariant: 'select',
            filterOptions: [
                { value: 'published', label: 'Published' },
                { value: 'draft', label: 'Draft' },
            ],
        },
    },
    {
        id: 'actions',
        header: 'Aksi',
        cell: ({ row }) => {
            const actions: RowAction<Article>[] = [
                {
                    label: 'Edit',
                    icon: <PencilIcon className="size-4" />,
                    onClick: onEdit,
                },
                {
                    label: 'Hapus',
                    icon: <TrashIcon className="size-4" />,
                    onClick: onDelete,
                    variant: 'destructive',
                    separator: true,
                },
            ];
            return <DataTableRowActions row={row.original} actions={actions} />;
        },
    },
];
```

---

## Komponen Pendukung

### `DataTableColumnHeader`

Gunakan untuk semua kolom yang perlu sorting atau pin.

```tsx
header: ({ column }) => (
    <DataTableColumnHeader column={column} title="Nama Kolom" />
)
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `column` | `Column<TData>` | Column instance dari TanStack Table |
| `title` | `string` | Teks header |
| `className` | `string` | Class tambahan |

Fitur: klik untuk sort asc/desc/clear, tombol pin ke kiri.

---

### `DataTableRowActions`

Dropdown menu aksi per baris.

```tsx
const actions: RowAction<Article>[] = [
    {
        label: 'Edit',
        icon: <PencilIcon className="size-4" />,
        onClick: (row) => router.visit(route('admin.articles.edit', row.id)),
    },
    {
        label: 'Hapus',
        icon: <TrashIcon className="size-4" />,
        onClick: (row) => setDeleteTarget(row),
        variant: 'destructive',
        separator: true,
    },
];

<DataTableRowActions row={row.original} actions={actions} label="Aksi" />
```

**Interface `RowAction<TData>`:**

| Prop | Type | Keterangan |
|------|------|------------|
| `label` | `string` | Teks menu item |
| `icon` | `ReactNode` | Icon di sebelah kiri label |
| `onClick` | `(row: TData) => void` | Handler saat diklik |
| `variant` | `'default' \| 'destructive'` | `destructive` untuk warna merah |
| `separator` | `boolean` | Tambahkan separator sebelum item ini |

---

## Filter Kolom

Tambahkan `meta.filterVariant` pada kolom untuk mengaktifkan filter di toolbar.

**Filter teks:**

```tsx
{
    accessorKey: 'name',
    header: 'Nama',
    meta: {
        filterVariant: 'text',
    },
}
```

**Filter select (dropdown dengan pilihan):**

```tsx
{
    accessorKey: 'status',
    header: 'Status',
    meta: {
        filterVariant: 'select',
        filterOptions: [
            { value: 'active', label: 'Aktif' },
            { value: 'inactive', label: 'Nonaktif' },
        ],
    },
}
```

---

## Server-Side Mode

Gunakan `mode="server"` untuk data besar yang difilter/sort/paginated di backend.

```tsx
const [tableState, setTableState] = useState<DataTableState>({
    globalFilter: '',
    sorting: [],
    columnFilters: [],
    pagination: { pageIndex: 0, pageSize: 20 },
});

// Kirim ke server via Inertia router dengan debounce
useEffect(() => {
    const timer = setTimeout(() => {
        router.get(route('admin.articles.index'), {
            search: tableState.globalFilter,
            page: tableState.pagination.pageIndex + 1,
            per_page: tableState.pagination.pageSize,
        }, { preserveState: true });
    }, 300);
    return () => clearTimeout(timer);
}, [tableState]);

<DataTable
    columns={columns}
    data={articles.data}
    mode="server"
    totalRows={articles.total}
    onStateChange={setTableState}
    isLoading={isLoading}
/>
```

---

## Contoh Lengkap: Halaman Index

```tsx
import { DataTable, DataTableColumnHeader, DataTableRowActions } from '@/components/data-table';
import type { ColumnDef } from '@tanstack/react-table';
import type { Article } from '@/types';

interface Props {
    articles: Article[];
}

const Index = ({ articles }: Props) => {
    const [deleteTarget, setDeleteTarget] = useState<Article | null>(null);

    const columns: ColumnDef<Article>[] = [
        {
            accessorKey: 'title',
            header: ({ column }) => (
                <DataTableColumnHeader column={column} title="Judul" />
            ),
        },
        {
            accessorKey: 'status',
            header: ({ column }) => (
                <DataTableColumnHeader column={column} title="Status" />
            ),
            meta: {
                filterVariant: 'select',
                filterOptions: [
                    { value: 'published', label: 'Published' },
                    { value: 'draft', label: 'Draft' },
                ],
            },
        },
        {
            id: 'actions',
            header: 'Aksi',
            cell: ({ row }) => (
                <DataTableRowActions
                    row={row.original}
                    actions={[
                        {
                            label: 'Edit',
                            onClick: (item) => router.visit(route('admin.articles.edit', item.id)),
                        },
                        {
                            label: 'Hapus',
                            onClick: setDeleteTarget,
                            variant: 'destructive',
                            separator: true,
                        },
                    ]}
                />
            ),
        },
    ];

    return (
        <div className="flex flex-col gap-4 p-2">
            <div className="flex items-center justify-between px-2">
                <div>
                    <h1 className="text-xl font-semibold">Artikel</h1>
                    <p className="text-sm text-muted-foreground">Kelola konten artikel.</p>
                </div>
                <Button asChild>
                    <Link href={route('admin.articles.create')}>Tambah Artikel</Link>
                </Button>
            </div>

            <div className="px-2">
                <DataTable
                    columns={columns}
                    data={articles}
                    title="Daftar Artikel"
                    description="Semua artikel yang terdaftar"
                />
            </div>
        </div>
    );
};
```

---

## Aturan

- **Wajib** menggunakan `DataTable` dari `@/components/data-table` untuk semua tabel yang kompleks (sortable/filterable/paginated).
- **Dilarang** membangun tabel dari `<table>` HTML mentah atau dari `Table` shadcn langsung untuk halaman data admin.
- Selalu gunakan `DataTableColumnHeader` untuk kolom yang perlu sorting.
- Selalu gunakan `DataTableRowActions` untuk kolom aksi — jangan buat tombol edit/hapus inline di cell.
- Definisikan kolom di file terpisah (`*-columns.tsx`) jika jumlah kolom lebih dari 3.

---

## Referensi Kode

Lihat implementasi nyata:

- `resources/js/pages/admin/agendas/columns.tsx` + `index.tsx`
- `resources/js/pages/admin/articles/components/article-columns.tsx`
- `resources/js/pages/admin/curricula/components/curriculum-columns.tsx`
- `resources/js/pages/admin/facilities/components/facility-columns.tsx`
- `resources/js/pages/admin/users/index.tsx`
