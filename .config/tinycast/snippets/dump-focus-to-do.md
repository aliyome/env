---
name: "Dump Focus To-Do"
enabled: true
show_confirmation: false
---
(async () => {
  const dump = {};
  const dbs = await indexedDB.databases();

  for (const { name } of dbs) {
    if (!name) continue;
    const db = await new Promise((res, rej) => {
      const req = indexedDB.open(name);
      req.onsuccess = () => res(req.result);
      req.onerror = () => rej(req.error);
    });

    dump[name] = {};
    for (const storeName of db.objectStoreNames) {
      const tx = db.transaction(storeName, 'readonly');
      const store = tx.objectStore(storeName);
      const [keys, values] = await Promise.all([
        new Promise((res, rej) => {
          const r = store.getAllKeys();
          r.onsuccess = () => res(r.result);
          r.onerror = () => rej(r.error);
        }),
        new Promise((res, rej) => {
          const r = store.getAll();
          r.onsuccess = () => res(r.result);
          r.onerror = () => rej(r.error);
        }),
      ]);
      dump[name][storeName] = store.keyPath
        ? values
        : keys.map((key, i) => ({ key, value: values[i] }));
    }
    db.close();
  }

  const json = JSON.stringify(
    dump,
    (_, v) => (typeof v === 'bigint' ? v.toString() : v),
    2
  );
  globalThis.__focusTodoDump = json;

  const blob = new Blob([json], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `focus-todo-dump-${new Date().toISOString().slice(0, 10)}.json`;
  a.click();
  setTimeout(() => URL.revokeObjectURL(url), 5000);

  console.log('Exported DBs:', Object.keys(dump), 'Size (bytes):', json.length);
})();
