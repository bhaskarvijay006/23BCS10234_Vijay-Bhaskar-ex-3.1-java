# 23BCS10234_Vijay-Bhaskar-ex-3.1-java

import React from "react";
import { motion } from "framer-motion";

/**
 * ProductCard
 * Props:
 *  - name: string
 *  - price: number (in rupees by default)
 *  - stock: number
 *  - currency?: string (ISO code, default: 'INR')
 *
 * Usage:
 * <ProductCard name="Wireless Mouse" price={799} stock={12} />
 */

export default function ProductCard({ name, price = 0, stock = 0, currency = "INR" }) {
  const inStock = Number(stock) > 0;
  const priceLabel = typeof price === "number"
    ? price.toLocaleString("en-IN", { style: "currency", currency })
    : price;

  return (
    <motion.article
      initial={{ opacity: 0, y: 6 }}
      animate={{ opacity: 1, y: 0 }}
      whileHover={{ scale: 1.02 }}
      transition={{ type: "spring", stiffness: 300, damping: 18 }}
      className="max-w-sm bg-white/80 backdrop-blur-md rounded-2xl shadow-lg p-4 grid gap-3 border border-gray-100"
    >
      <div className="flex items-start justify-between gap-3">
        <div>
          <h3 className="text-lg font-semibold leading-tight text-slate-900">{name}</h3>
          <p className="mt-1 text-sm text-slate-500">{inStock ? `${stock} available` : "No units available"}</p>
        </div>
        <div className="text-right">
          <div className="text-sm text-slate-500">Price</div>
          <div className="mt-1 text-xl font-bold text-slate-900">{priceLabel}</div>
        </div>
      </div>

      <div className="flex items-center justify-between">
        <span
          className={`inline-flex items-center gap-2 px-3 py-1 rounded-full text-sm font-medium
            ${inStock ? "bg-green-50 text-green-700" : "bg-red-50 text-red-700"}`}
        >
          <svg
            className="w-4 h-4"
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <circle cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="0" />
          </svg>
          {inStock ? "In stock" : "Out of stock"}
        </span>

        <button
          disabled={!inStock}
          className={`px-4 py-2 rounded-xl text-sm font-semibold shadow-sm transition-all focus:outline-none
            ${inStock ? "bg-slate-900 text-white hover:scale-101" : "bg-gray-200 text-gray-500 cursor-not-allowed"}`}
          aria-disabled={!inStock}
        >
          {inStock ? "Add to cart" : "Unavailable"}
        </button>
      </div>

      <small className="block text-xs text-slate-400 mt-1">SKU: auto-generated</small>
    </motion.article>
  );
}
