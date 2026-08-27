## Video Run Timing: **54.21**

---

## **[check markdown doubts in this link]** (https://github.com/mattcone/markdown-guide/tree/master/_basic-syntax)

![Empty Image Placeholder](https://via.placeholder.com/70x25?text=Image)

[comment]: # "blockquote"

> In this code prblm fixed....

```
   return (
     <Link
       href={link.route}
       key={link.label}
       className="{cn('flex gap-4 items-center p-4 rounded-lg justify-start,{'bg-blue-1': isActive,})}"
     >
       <Image
         src={link.imgUrl}
         alt={link.label}
         width={24}
         height={24}
       />
       <p className="text-lg font-semibold max-lg:hidden">
         {link.label}
       </p>
     </Link>
   );
```

> doubt codes

```
{sidebarLinks.map((link) => {
  const isActive =
    pathname === link.route || pathname.startsWith(link.route);

  return (
    <Link
      href={link.route}
      key={link.label}
      className={cn(
        "flex gap-4 items-center p-4 rounded-lg justify-start",
        { "bg-blue-1": isActive }
      )}
    >
      <Image
        src={link.imgUrl}
        alt={link.label}
        width={24}
        height={24}
      />
      <p className="text-lg font-semibold max-lg:hidden">
        {link.label}
      </p>
    </Link>
  );
})}
```
