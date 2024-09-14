Welcome to the BlogBiz wiki!
```"use client";

import { useState } from "react";
import axios from "axios";
import { useRouter } from "next/navigation";

export default function AddProduct() {
  const [name, setName] = useState("");
  const [priceInCents, setPriceInCents] = useState(0);
  const [description, setDescription] = useState("");
  const [filePath, setFilePath] = useState("");
  const [imagePath, setImagePath] = useState("");
  const [isAvailableForPurchase, setIsAvailableForPurchase] = useState(true);
  const router = useRouter();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    try {
      await axios.post("/api/products", {
        name,
        priceInCents,
        description,
        filePath,
        imagePath,
        isAvailableForPurchase,
      });
      router.push("/admin/products");
    } catch (error) {
      console.error("Error adding product", error);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label>Name</label>
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Price (in cents)</label>
        <input
          type="number"
          value={priceInCents}
          onChange={(e) => setPriceInCents(Number(e.target.value))}
          required
        />
      </div>
      <div>
        <label>Description</label>
        <textarea
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          required
        />
      </div>
      <div>
        <label>File Path</label>
        <input
          type="text"
          value={filePath}
          onChange={(e) => setFilePath(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Image Path</label>
        <input
          type="text"
          value={imagePath}
          onChange={(e) => setImagePath(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Available for Purchase</label>
        <input
          type="checkbox"
          checked={isAvailableForPurchase}
          onChange={(e) => setIsAvailableForPurchase(e.target.checked)}
        />
      </div>
      <button type="submit">Add Product</button>
    </form>
  );
}```