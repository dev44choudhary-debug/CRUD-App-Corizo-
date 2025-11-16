# CRUD-App-Corizo-
This application will help you to add, delete(edit), update and read names and their details using this CRUD application.


Here;s the code for the following CRUD application.

<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Enhanced CRUD App</title>

<style>
  body {
    font-family: "Inter", Arial, sans-serif;
    padding: 20px;
    background: #f4f6f8;
  }
  .container {
    max-width: 900px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 14px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.08);
  }
  h1 { margin-bottom: 8px; font-size: 1.8rem; }

  /* Form */
  form {
    display: grid;
    grid-template-columns: 1fr 1fr auto;
    gap: 10px;
    margin-bottom: 20px;
  }
  label { font-size: 0.9rem; font-weight: 600; }
  input[type=text], input[type=email], input[type=search] {
    width: 100%;
    padding: 10px;
    border-radius: 6px;
    border: 1px solid #ccc;
  }
  button {
    padding: 10px 15px;
    border-radius: 8px;
    cursor: pointer;
    border: none;
    font-weight: 600;
  }
  .btn-primary { background:#2563eb; color:white; }
  .btn-reset   { background:#e5e7eb; }
  .btn-danger  { background:#ef4444; color:white; }
  .btn-ghost   { background:#f3f4f6; }

  /* Search + sort */
  .toolbar {
    display: flex;
    justify-content: space-between;
    margin-bottom: 15px;
    flex-wrap: wrap;
    gap: 10px;
  }

  select {
    padding: 10px;
    border-radius: 6px;
    border: 1px solid #ccc;
  }

  /* Table */
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
  }
  th, td {
    padding: 12px;
    border-bottom: 1px solid #eee;
  }
  th { background: #f9fafb; text-align:left; font-weight:600; }
  tr {
    transition: 0.2s;
  }
  tr:hover {
    background: #f1f5f9;
  }

</style>
</head>

<body>
<div class="container">
  <h1>Enhanced CRUD App</h1>
  <p>Now with search, sorting, better UI & animations.</p>

  <!-- Form -->
  <form id="form">
    <div>
      <label>Name</label>
      <input type="text" id="name" required>
    </div>
    <div>
      <label>Email</label>
      <input type="email" id="email" required>
    </div>
    <div>
      <input type="hidden" id="editId">
      <button class="btn-primary" type="submit" id="saveBtn">Add</button>
      <button type="button" class="btn-reset" id="resetBtn">Reset</button>
    </div>
  </form>

  <!-- Search + Sort -->
  <div class="toolbar">
    <input type="search" id="search" placeholder="Search by name or email...">
    
    <select id="sort">
      <option value="">Sort By</option>
      <option value="name">Name (A–Z)</option>
      <option value="email">Email (A–Z)</option>
    </select>
  </div>

  <!-- Table -->
  <table>
    <thead>
      <tr><th>#</th><th>Name</th><th>Email</th><th>Actions</th></tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
  const LS_KEY = "enhanced_crud_data";

  function load() {
    return JSON.parse(localStorage.getItem(LS_KEY) || "[]");
  }
  function save(data) {
    localStorage.setItem(LS_KEY, JSON.stringify(data));
  }

  const form = document.getElementById("form");
  const nameInput = document.getElementById("name");
  const emailInput = document.getElementById("email");
  const editIdInput = document.getElementById("editId");
  const saveBtn = document.getElementById("saveBtn");
  const resetBtn = document.getElementById("resetBtn");
  const tableBody = document.getElementById("tableBody");
  const search = document.getElementById("search");
  const sort = document.getElementById("sort");

  function render() {
    let items = load();

    // search
    const s = search.value.toLowerCase();
    items = items.filter(x =>
      x.name.toLowerCase().includes(s) ||
      x.email.toLowerCase().includes(s)
    );

    // sort
    if (sort.value === "name") items.sort((a,b)=>a.name.localeCompare(b.name));
    if (sort.value === "email") items.sort((a,b)=>a.email.localeCompare(b.email));

    tableBody.innerHTML = "";

    if (items.length === 0) {
      tableBody.innerHTML = `<tr><td colspan="4" style="text-align:center;padding:20px;color:#777">No records found</td></tr>`;
      return;
    }

    items.forEach((item, i) => {
      const row = document.createElement("tr");

      row.innerHTML = `
        <td>${i+1}</td>
        <td>${item.name}</td>
        <td>${item.email}</td>
        <td>
          <button class="btn-ghost" onclick="editItem('${item.id}')">Edit</button>
          <button class="btn-danger" onclick="deleteItem('${item.id}')">Delete</button>
        </td>
      `;

      tableBody.appendChild(row);
    });
  }

  function addItem(name, email) {
    const data = load();
    data.push({ id: Date.now(), name, email });
    save(data);
    render();
  }

  function editItem(id) {
    const data = load();
    const item = data.find(x => x.id == id);
    editIdInput.value = id;
    nameInput.value = item.name;
    emailInput.value = item.email;
    saveBtn.textContent = "Update";
  }

  function deleteItem(id) {
    if (!confirm("Delete this record?")) return;
    let data = load();
    data = data.filter(x => x.id != id);
    save(data);
    render();
  }

  form.addEventListener("submit", e => {
    e.preventDefault();

    const name = nameInput.value.trim();
    const email = emailInput.value.trim();
    const editId = editIdInput.value;

    if (editId) {
      // update
      const data = load();
      const idx = data.findIndex(x => x.id == editId);
      data[idx].name = name;
      data[idx].email = email;
      save(data);
      saveBtn.textContent = "Add";
    } else {
      addItem(name, email);
    }

    form.reset();
    editIdInput.value = "";
    render();
  });

  resetBtn.addEventListener("click", () => {
    editIdInput.value = "";
    form.reset();
    saveBtn.textContent = "Add";
  });

  search.addEventListener("input", render);
  sort.addEventListener("change", render);

  render();
</script>

</body>
</html>
