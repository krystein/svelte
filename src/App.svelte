<script lang="ts">
  interface User {
    id: number;
    name: string;
    email: string;
  }

  let users: User[] = [
    { id: 1, name: "Alice", email: "alice@mail.com" },
    { id: 2, name: "Bob", email: "bob@mail.com" }
  ];

  let name: string = "";
  let email: string = "";
  let editingId: number | null = null;

  function saveUser(): void {
    if (!name.trim() || !email.trim()) return;

    if (editingId !== null) {
      users = users.map((user) =>
        user.id === editingId ? { ...user, name, email } : user
      );
      editingId = null;
    } else {
      users = [...users, { id: Date.now(), name, email }];
    }

    resetForm();
  }

  function editUser(user: User): void {
    name = user.name;
    email = user.email;
    editingId = user.id;
  }
  function deleteUser(id: number): void {
    users = users.filter((user) => user.id !== id);
    if (editingId === id) resetForm();
  }

  function resetForm(): void {
    name = "";
    email = "";
    editingId = null;
  }
</script>

<h1>User Manager (Svelte + TypeScript CRUD)</h1>

<form on:submit|preventDefault={saveUser} class="form">
  <input
    type="text"
    placeholder="Name"
    bind:value={name}
    required
  />
  <input
    type="email"
    placeholder="Email"
    bind:value={email}
    required
  />
  <button type="submit">
    {editingId ? "Update User" : "Add User"}
  </button>
  {#if editingId}
    <button type="button" on:click={resetForm}>Cancel</button>
  {/if}
</form>

<ul class="user-list">
  {#each users as user (user.id)}
    <li>
      <span><strong>{user.name}</strong> ({user.email})</span>
      <div class="actions">
        <button on:click={() => editUser(user)}>Edit</button>
        <button on:click={() => deleteUser(user.id)}>Delete</button>
      </div>
    </li>
  {/each}
</ul>

<style>
  h1 {
    color: #ff3e00;
    margin-bottom: 1rem;
  }

  .form {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }

  input {
    padding: 0.4rem;
    border: 1px solid #ddd;
    border-radius: 4px;
  }

  button {
    padding: 0.4rem 0.8rem;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    background: #ff3e00;
    color: white;
    font-weight: bold;
  }

  button:hover {
    opacity: 0.9;
  }

  .user-list {
    list-style: none;
    padding: 0;
  }

  .user-list li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.6rem;
    border-bottom: 1px solid #eee;
  }

  .actions button {
    margin-left: 0.5rem;
    background: #555;
  }

  .actions button:last-child {
    background: #d33;
  }
</style>
