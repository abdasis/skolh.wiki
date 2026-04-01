# Form Components

Semua form di project ini **wajib** menggunakan komponen dari `resources/js/components/form/`. Jangan buat input field manual — semua sudah tersedia dan sudah handle label, error, dan description secara konsisten.

## Import

```ts
import {
    FormInput,
    FormPassword,
    FormTextarea,
    FormSelect,
    FormCheckbox,
    FormDatePicker,
    FormMultiSelect,
    FormIconPicker,
    FormLabel,
    FormSubmit,
} from '@/components/form';
```

---

## Komponen yang Tersedia

### `FormInput`

Input teks standar.

```tsx
<FormInput
    label="Nama"
    value={data.name}
    onChange={(e) => setData('name', e.target.value)}
    error={errors.name}
    required
/>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `label` | `string` | Label field (wajib) |
| `error` | `string` | Pesan error dari server/validasi |
| `description` | `string` | Teks bantuan di bawah input |
| `required` | `boolean` | Tampilkan tanda `*` di label |
| `...rest` | `React.ComponentProps<'input'>` | Semua props native input |

---

### `FormPassword`

Input password dengan toggle show/hide.

```tsx
<FormPassword
    label="Password"
    value={data.password}
    onChange={(e) => setData('password', e.target.value)}
    error={errors.password}
    required
    labelRight={
        <a href="/forgot-password" className="text-sm underline">Lupa password?</a>
    }
/>
```

**Props tambahan dari `FormInput`:**

| Prop | Type | Keterangan |
|------|------|------------|
| `labelRight` | `ReactNode` | Konten di sisi kanan label (misal: link "Lupa password") |

---

### `FormTextarea`

Textarea untuk teks panjang.

```tsx
<FormTextarea
    label="Deskripsi"
    value={data.description}
    onChange={(e) => setData('description', e.target.value)}
    error={errors.description}
    rows={4}
/>
```

**Props:** Sama seperti `FormInput`, menerima semua props native `<textarea>`.

---

### `FormSelect`

Dropdown select dengan opsi statis.

```tsx
<FormSelect
    label="Status"
    value={data.status}
    onValueChange={(val) => setData('status', val)}
    options={[
        { value: 'active', label: 'Aktif' },
        { value: 'inactive', label: 'Nonaktif' },
    ]}
    error={errors.status}
    placeholder="Pilih status..."
    required
/>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `value` | `string` | Nilai terpilih |
| `onValueChange` | `(value: string) => void` | Callback saat nilai berubah |
| `options` | `SelectOption[]` | Array `{ value, label }` |
| `placeholder` | `string` | Teks placeholder |

---

### `FormCheckbox`

Checkbox dengan label.

```tsx
<FormCheckbox
    label="Tampilkan di halaman utama"
    checked={data.is_featured}
    onCheckedChange={(checked) => setData('is_featured', checked)}
    error={errors.is_featured}
    description="Centang jika konten ini ingin ditampilkan di homepage"
/>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `checked` | `boolean` | Status checkbox |
| `onCheckedChange` | `(checked: boolean) => void` | Callback saat status berubah |

---

### `FormDatePicker`

Date picker dengan dua mode: `single` dan `range`.

**Mode Single:**

```tsx
<FormDatePicker
    label="Tanggal Mulai"
    value={data.start_date ? parseLocalDate(data.start_date) : undefined}
    onChange={(date) => setData('start_date', date ? formatLocalDate(date) : '')}
    error={errors.start_date}
    required
/>
```

**Mode Range:**

```tsx
<FormDatePicker
    mode="range"
    label="Periode"
    value={dateRange}
    onChange={setDateRange}
    numberOfMonths={2}
/>
```

**Helper functions:**

| Fungsi | Keterangan |
|--------|------------|
| `parseLocalDate(str)` | Parse string `YYYY-MM-DD` ke `Date` tanpa timezone shift |
| `formatLocalDate(date)` | Format `Date` ke string `YYYY-MM-DD` tanpa timezone shift |

> Selalu gunakan `parseLocalDate` dan `formatLocalDate` — jangan gunakan `new Date(str)` atau `date.toISOString()` karena bisa menyebabkan off-by-one akibat timezone.

**Props tambahan:**

| Prop | Type | Keterangan |
|------|------|------------|
| `mode` | `'single' \| 'range'` | Default `'single'` |
| `presets` | `DatePreset[] \| DateRangePreset[]` | Shortcut tanggal |
| `fromDate` / `toDate` | `Date` | Batasi rentang kalender |
| `captionLayout` | `'label' \| 'dropdown' \| ...` | Tampilan navigasi bulan/tahun |

---

### `FormMultiSelect`

Multi-select dengan badge untuk multiple values.

```tsx
<FormMultiSelect
    label="Kategori"
    options={categories.map((c) => ({ value: String(c.id), label: c.name }))}
    defaultValue={data.category_ids}
    onValueChange={(vals) => setData('category_ids', vals)}
    error={errors.category_ids}
    placeholder="Pilih kategori..."
    maxCount={3}
/>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `options` | `MultiSelectOption[]` | Array `{ value, label, icon? }` |
| `defaultValue` | `string[]` | Nilai awal terpilih |
| `onValueChange` | `(value: string[]) => void` | Callback saat nilai berubah |
| `maxCount` | `number` | Maksimal badge tampil sebelum collapse |

---

### `FormIconPicker`

Picker untuk memilih icon dari library Lucide.

```tsx
<FormIconPicker
    label="Icon"
    value={data.icon}
    onChange={(val) => setData('icon', val)}
    error={errors.icon}
/>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `value` | `string` | Nama icon Lucide (PascalCase, misal: `BookOpen`) |
| `onChange` | `(value: string) => void` | Callback saat icon dipilih |

---

### `FormSubmit`

Tombol submit dengan state loading dan success.

```tsx
<FormSubmit processing={form.processing} successful={form.wasSuccessful}>
    Simpan
</FormSubmit>
```

**Props:**

| Prop | Type | Keterangan |
|------|------|------------|
| `processing` | `boolean` | Tampilkan spinner saat `true` |
| `successful` | `boolean` | Tampilkan icon sukses saat `true` |
| `disabled` | `boolean` | Disable tombol secara manual |

---

## Contoh Lengkap: Form dengan Inertia

```tsx
import { useForm } from '@inertiajs/react';
import { FormInput, FormSelect, FormTextarea, FormSubmit } from '@/components/form';
import { route } from '@/routes';

interface FormData {
    title: string;
    status: string;
    content: string;
}

const ArticleForm = () => {
    const form = useForm<FormData>({
        title: '',
        status: 'draft',
        content: '',
    });

    const handleSubmit = (e: React.FormEvent) => {
        e.preventDefault();
        form.post(route('admin.articles.store'));
    };

    return (
        <form onSubmit={handleSubmit} className="space-y-4">
            <FormInput
                label="Judul"
                value={form.data.title}
                onChange={(e) => form.setData('title', e.target.value)}
                error={form.errors.title}
                required
            />

            <FormSelect
                label="Status"
                value={form.data.status}
                onValueChange={(val) => form.setData('status', val)}
                options={[
                    { value: 'draft', label: 'Draft' },
                    { value: 'published', label: 'Published' },
                ]}
                error={form.errors.status}
                required
            />

            <FormTextarea
                label="Konten"
                value={form.data.content}
                onChange={(e) => form.setData('content', e.target.value)}
                error={form.errors.content}
                rows={6}
            />

            <FormSubmit processing={form.processing} successful={form.wasSuccessful}>
                Simpan Artikel
            </FormSubmit>
        </form>
    );
};
```

---

## Aturan

- **Wajib** menggunakan komponen dari `@/components/form` untuk semua field form.
- **Dilarang** membuat input field manual dengan `<input>`, `<select>`, atau `<textarea>` langsung di page/component.
- Error dari Inertia (`form.errors.field`) langsung diteruskan ke prop `error`.
- Untuk date yang dikirim ke server, selalu gunakan `formatLocalDate()` agar format konsisten `YYYY-MM-DD`.

---

## Referensi Kode

Lihat implementasi nyata:

- `resources/js/pages/admin/agendas/components/agenda-form.tsx`
- `resources/js/pages/admin/articles/components/article-form.tsx`
- `resources/js/pages/admin/curricula/components/curriculum-form.tsx`
- `resources/js/pages/admin/facilities/components/facility-form.tsx`
