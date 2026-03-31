# Panduan Membuat UI Components

Dokumen ini adalah panduan untuk semua kontributor saat membangun komponen UI — card, stats card, dan dialog. Ikuti pola ini supaya tampilan konsisten di seluruh aplikasi.

---

## Konsep Dasar: Double-Wrapper Pattern

Semua komponen di sini pakai dua lapisan pembungkus. Ini yang bikin tampilannya konsisten dan punya "kedalaman" visual.

```
[Outer Wrapper] — bingkai visual, gradient, ring luar
    [Header / Label]
    [Inner Wrapper] — area konten, bg putih/gelap, ring dalam
        [Konten utama]
```

**Aturan sederhana:**
- **Title, label, header** selalu di outer wrapper
- **Konten, form, data** selalu di inner wrapper

---

## Standard Card

Untuk card yang berisi form, list, tabel, atau konten apapun.

```tsx
<div className="overflow-hidden rounded-2xl bg-gradient-to-b from-muted/60 to-muted/30 p-1 ring-1 ring-foreground/8">

    {/* Header di outer wrapper */}
    <div className="flex items-center justify-between gap-2 px-5 py-4">
        <div className="space-y-0.5">
            <CardTitle>Judul Card</CardTitle>
            <CardDescription>Deskripsi singkat.</CardDescription>
        </div>
        {/* Tombol aksi (opsional) */}
        <Button variant="ghost" size="sm">Edit</Button>
    </div>

    {/* Konten di inner wrapper */}
    <div className="overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">
        <div className="p-5">
            {/* isi card */}
        </div>
    </div>

</div>
```

### Card dengan Tabel

Kalau isinya tabel, tidak perlu `p-5` di inner — biarkan tabel mepet ke tepi supaya garis tabel sejajar dengan ring:

```tsx
<div className="overflow-hidden rounded-2xl bg-gradient-to-b from-muted/60 to-muted/30 p-1 ring-1 ring-foreground/8">
    <div className="flex items-center justify-between gap-2 px-5 py-4">
        <div className="space-y-0.5">
            <CardTitle>Daftar Data</CardTitle>
            <CardDescription>Semua item terdaftar.</CardDescription>
        </div>
    </div>
    <div className="overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">
        {/* Tabel langsung, tanpa div p-5 */}
        <Table>...</Table>
    </div>
</div>
```

### Aturan Standard Card

| Bagian | Class |
|--------|-------|
| Outer wrapper | `overflow-hidden rounded-2xl bg-gradient-to-b from-muted/60 to-muted/30 p-1 ring-1 ring-foreground/8` |
| Header area | `flex items-center justify-between gap-2 px-5 py-4` |
| Inner wrapper | `overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6` |
| Konten biasa | `p-5` |

**Yang tidak boleh dilakukan:**
- Jangan pakai `Card`, `CardHeader`, `CardContent` dari Shadcn — langsung pakai `div`
- Jangan tambah `shadow-*` di outer wrapper — sudah cukup dengan ring
- Jangan naruh konten di outer wrapper (kecuali header)

---

## Destructive Card

Untuk aksi berbahaya seperti hapus akun, reset data, dll. Perbedaannya cuma di warna gradient dan ring outer.

```tsx
<div className="overflow-hidden rounded-2xl bg-gradient-to-b from-destructive/10 to-destructive/5 p-1 ring-1 ring-destructive/20">

    {/* Header sederhana — tidak perlu justify-between */}
    <div className="px-5 py-4">
        <CardTitle>Zona Berbahaya</CardTitle>
        <CardDescription>Tindakan ini tidak bisa dibatalkan.</CardDescription>
    </div>

    {/* Inner sama seperti biasa */}
    <div className="overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">
        <div className="p-5">
            {/* tombol destructive dan penjelasan */}
        </div>
    </div>

</div>
```

**Perbedaan dari standard card:**
- Gradient: `from-destructive/10 to-destructive/5` (merah redup)
- Ring outer: `ring-destructive/20`
- Inner tetap sama: `bg-background/90 ring-foreground/6`
- Header lebih sederhana, tanpa tombol aksi

---

## Stats Card

Untuk menampilkan angka ringkasan/metrik di bagian atas halaman. Dibuat sebagai komponen dengan array of cards.

```tsx
interface StatCard {
    title: string;
    value: number;
    icon: React.ElementType;
    iconColor: string;
    bgColor: string;
    valueColor: string;
    sub: string;
}

const FooStatsCards = ({ stats }: { stats: Stats }) => {
    const cards: StatCard[] = [
        {
            title: 'Total',
            value: stats.total,
            icon: UsersIcon,
            iconColor: 'text-blue-600 dark:text-blue-400',
            bgColor: 'bg-blue-50 dark:bg-blue-950/50',
            valueColor: '',
            sub: 'Semua data terdaftar',
        },
        {
            title: 'Aktif',
            value: stats.active,
            icon: CheckCircleIcon,
            iconColor: 'text-green-600 dark:text-green-400',
            bgColor: 'bg-green-50 dark:bg-green-950/50',
            valueColor: 'text-green-700 dark:text-green-400',
            sub: 'Dapat mengakses sistem',
        },
    ];

    return (
        <div className="grid grid-cols-2 gap-2 px-2 lg:grid-cols-4">
            {cards.map((card, index) => (
                <div
                    key={index}
                    className="overflow-hidden rounded-2xl bg-gradient-to-b from-muted/60 to-muted/30 p-1 ring-1 ring-foreground/8"
                >
                    {/* Title di outer */}
                    <div className="px-4 pt-3 pb-3">
                        <p className="text-xs font-medium text-muted-foreground">{card.title}</p>
                    </div>
                    {/* Value + icon di inner */}
                    <div className="overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">
                        <div className="flex items-center gap-3 p-4">
                            <div className={`shrink-0 rounded-lg p-2.5 ${card.bgColor}`}>
                                <card.icon className={`h-5 w-5 ${card.iconColor}`} />
                            </div>
                            <div className="min-w-0 flex-1">
                                <p className={`text-2xl font-bold leading-tight ${card.valueColor}`}>{card.value}</p>
                                <p className="truncate text-xs text-muted-foreground">{card.sub}</p>
                            </div>
                        </div>
                    </div>
                </div>
            ))}
        </div>
    );
};
```

### Aturan Stats Card

| Bagian | Class |
|--------|-------|
| Grid | `grid grid-cols-2 gap-2 px-2 lg:grid-cols-4` |
| Card outer | `overflow-hidden rounded-2xl bg-gradient-to-b from-muted/60 to-muted/30 p-1 ring-1 ring-foreground/8` |
| Title area | `px-4 pt-3 pb-3` |
| Title text | `text-xs font-medium text-muted-foreground` |
| Card inner | `overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6` |
| Content area | `flex items-center gap-3 p-4` |
| Icon container | `shrink-0 rounded-lg p-2.5 {bgColor}` |
| Icon | `h-5 w-5 {iconColor}` |
| Angka nilai | `text-2xl font-bold leading-tight {valueColor}` |
| Sub text | `truncate text-xs text-muted-foreground` |

### Palet Warna

Pilih warna berdasarkan makna data:

| Semantik | iconColor | bgColor | valueColor |
|----------|-----------|---------|------------|
| Netral / total | `text-blue-600 dark:text-blue-400` | `bg-blue-50 dark:bg-blue-950/50` | `''` (default) |
| Positif / aktif | `text-green-600 dark:text-green-400` | `bg-green-50 dark:bg-green-950/50` | `text-green-700 dark:text-green-400` |
| Negatif / nonaktif | `text-red-600 dark:text-red-400` | `bg-red-50 dark:bg-red-950/50` | `text-red-700 dark:text-red-400` |
| Peringatan / baru | `text-amber-600 dark:text-amber-400` | `bg-amber-50 dark:bg-amber-950/50` | `text-amber-700 dark:text-amber-400` |
| Ungu / spesial | `text-purple-600 dark:text-purple-400` | `bg-purple-50 dark:bg-purple-950/50` | `text-purple-700 dark:text-purple-400` |

> `valueColor: ''` artinya biarkan warna angka mengikuti warna teks default (foreground). Pakai ini untuk card "total" yang netral.

---

## Dialog

### Standard Dialog (Form / Konten Panjang)

```tsx
import {
    Dialog,
    DialogClose,
    DialogContent,
    DialogDescription,
    DialogFooter,
    DialogHeader,
    DialogTitle,
} from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';
import { XIcon } from 'lucide-react';

<Dialog>
    <DialogContent
        showCloseButton={false}
        className="w-full max-w-3xl overflow-hidden rounded-2xl border-0 bg-gradient-to-b from-muted/60 to-muted/30 p-2 shadow-xl ring-1 ring-foreground/8 backdrop-blur-sm"
    >
        <div className="flex flex-col gap-0 overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">

            <DialogHeader className="flex flex-row items-center justify-between gap-2 border-b border-foreground/6 bg-muted/30 px-5 py-4">
                <div className="flex flex-col gap-0.5">
                    <DialogTitle>Judul Dialog</DialogTitle>
                    <DialogDescription>Deskripsi singkat.</DialogDescription>
                </div>
                <DialogClose asChild>
                    <Button variant="ghost" size="icon" className="size-7 shrink-0">
                        <XIcon className="size-4" />
                        <span className="sr-only">Close</span>
                    </Button>
                </DialogClose>
            </DialogHeader>

            <div className="max-h-[70vh] overflow-y-auto">
                <div className="p-5">
                    {/* konten form */}
                </div>
            </div>

            <DialogFooter className="-mx-0 -mb-0 rounded-b-xl border-t border-foreground/6 bg-muted/30 px-5 py-4">
                <DialogClose asChild>
                    <Button variant="outline">Batal</Button>
                </DialogClose>
                <Button>Simpan</Button>
            </DialogFooter>

        </div>
    </DialogContent>
</Dialog>
```

### Confirmation Dialog (Delete / Warning)

Untuk aksi yang butuh konfirmasi singkat. Sama persis strukturnya, cuma ukurannya lebih kecil.

```tsx
<DialogContent
    showCloseButton={false}
    className="w-full max-w-md overflow-hidden rounded-2xl border-0 bg-gradient-to-b from-muted/60 to-muted/30 p-2 shadow-xl ring-1 ring-foreground/8 backdrop-blur-sm"
>
    <div className="flex flex-col gap-0 overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6">

        <DialogHeader className="flex flex-row items-center justify-between gap-2 border-b border-foreground/6 bg-muted/30 px-5 py-4">
            <div className="flex flex-col gap-0.5">
                <DialogTitle>Hapus Data?</DialogTitle>
                <DialogDescription>Aksi ini tidak bisa dibatalkan.</DialogDescription>
            </div>
            <DialogClose asChild>
                <Button variant="ghost" size="icon" className="size-7 shrink-0">
                    <XIcon className="size-4" />
                    <span className="sr-only">Close</span>
                </Button>
            </DialogClose>
        </DialogHeader>

        <div className="p-5">
            <p className="text-sm text-muted-foreground">
                Apakah kamu yakin ingin menghapus item ini?
            </p>
        </div>

        <DialogFooter className="-mx-0 -mb-0 rounded-b-xl border-t border-foreground/6 bg-muted/30 px-5 py-4">
            <DialogClose asChild>
                <Button variant="outline">Batal</Button>
            </DialogClose>
            <Button variant="destructive">Hapus</Button>
        </DialogFooter>

    </div>
</DialogContent>
```

### Aturan Dialog

| Bagian | Class |
|--------|-------|
| `DialogContent` | `w-full max-w-3xl overflow-hidden rounded-2xl border-0 bg-gradient-to-b from-muted/60 to-muted/30 p-2 shadow-xl ring-1 ring-foreground/8 backdrop-blur-sm` |
| Inner wrapper | `flex flex-col gap-0 overflow-hidden rounded-xl bg-background/90 ring-1 ring-foreground/6` |
| `DialogHeader` | `flex flex-row items-center justify-between gap-2 border-b border-foreground/6 bg-muted/30 px-5 py-4` |
| Body scroll wrapper | `max-h-[70vh] overflow-y-auto` |
| Body konten | `p-5` |
| `DialogFooter` | `-mx-0 -mb-0 rounded-b-xl border-t border-foreground/6 bg-muted/30 px-5 py-4` |

**Ukuran dialog:**

| Jenis | `max-w-` |
|-------|----------|
| Konfirmasi / delete | `max-w-md` |
| Form singkat | `max-w-lg` atau `max-w-xl` |
| Form kompleks / multi-section | `max-w-2xl` atau `max-w-3xl` |

**Yang tidak boleh dilakukan:**
- Jangan pakai `Sheet` untuk modal/dialog
- `showCloseButton={false}` wajib ada di `DialogContent`
- Selalu tambahkan `XIcon` close button manual di header
- Body wajib punya `max-h-[70vh] overflow-y-auto` meskipun kontennya pendek

---

## Page Layout Spacing

Struktur halaman standar untuk halaman yang punya title + stats + tabel.

```tsx
<div className="flex flex-col gap-4 p-2">

    {/* Page Title */}
    <div className="flex items-center justify-between px-2">
        <div>
            <h1 className="text-xl font-semibold">Judul Halaman</h1>
            <p className="text-sm text-muted-foreground">Deskripsi singkat.</p>
        </div>
        <Button asChild>
            <Link href={...}>Tambah Data</Link>
        </Button>
    </div>

    {/* Stats Cards — komponen ini sudah punya px-2 sendiri */}
    <FooStatsCards stats={stats} />

    {/* Tabel */}
    <div className="px-2">
        <DataTable ... />
    </div>

</div>
```

### Aturan Spacing

| Section | Class |
|---------|-------|
| Outer container | `flex flex-col gap-4 p-2` |
| Page title wrapper | `flex items-center justify-between px-2` |
| Stats grid (di dalam komponen) | `grid grid-cols-2 gap-2 px-2 lg:grid-cols-4` |
| Table wrapper | `px-2` |

- `gap-4` antar section — tidak boleh `gap-6`, tidak boleh `gap-3`
- `px-2` di setiap child langsung — konsisten di semua section
- Stats card dibungkus `px-2` di dalam komponennya sendiri, jadi tidak perlu wrapper lagi di luar

---

## Token Warna Quick Reference

| Token | Dipakai untuk |
|-------|---------------|
| `from-muted/60 to-muted/30` | Outer gradient — card dan dialog normal |
| `from-destructive/10 to-destructive/5` | Outer gradient — destructive card |
| `bg-background/90` | Inner wrapper semua komponen |
| `ring-foreground/8` | Outer ring — card dan dialog |
| `ring-foreground/6` | Inner ring — semua komponen |
| `ring-destructive/20` | Outer ring — destructive card |
| `border-foreground/6` | Separator header/footer dialog |
| `bg-muted/30` | Background header dan footer dialog |
| `backdrop-blur-sm` | Efek blur background dialog |

---

## Anti-Pattern — Jangan Lakukan Ini

```tsx
// SALAH: pakai komponen Card dari Shadcn
<Card>
    <CardHeader>...</CardHeader>
    <CardContent>...</CardContent>
</Card>

// SALAH: pakai Sheet sebagai modal
<Sheet>...</Sheet>

// SALAH: lupa showCloseButton={false}
<DialogContent>...</DialogContent>

// SALAH: px tidak konsisten antar section
<div className="flex flex-col gap-4 p-2">
    <div className="px-4">...</div>   {/* harusnya px-2 */}
    <div className="px-2">...</div>
</div>

// SALAH: gap yang berbeda
<div className="flex flex-col gap-6 p-2">  {/* harusnya gap-4 */}

// SALAH: shadow di card
<div className="... shadow-md">  {/* card tidak pakai shadow, cukup ring */}
```

---

## Referensi Kode

Lihat implementasi nyata di file ini:

- `resources/js/pages/admin/users/index.tsx` — contoh stats card dan page layout lengkap
