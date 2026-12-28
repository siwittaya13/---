# ---
เป็นแอปสำหรับตามหาหมาที่หายออกจากบ้าน
ช่วยเขียนโค๊ดimport { useEffect, useState } from 'react';
import {
  addDoc, collection, deleteDoc, doc, onSnapshot, orderBy, query,
  serverTimestamp, updateDoc,
} from 'firebase/firestore';
import type { User } from 'firebase/auth';
import { db } from '../firebase';
import type { DogReport, DogStatus, NewReportInput } from '../types';

const reportsCol = collection(db, 'reports');

/** ฟังข้อมูลแบบเรียลไทม์ ทุกการเปลี่ยนแปลงจะอัปเดตหมุดบนแผนที่ทันที */
export function useReports() {
  const [reports, setReports] = useState<DogReport[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const q = query(reportsCol, orderBy('createdAt', 'desc'));
    return onSnapshot(
      q,
      (snap) => {
        setReports(
          snap.docs.map((d) => ({
            id: d.id,
            ...(d.data({ serverTimestamps: 'estimate' }) as Omit<DogReport, 'id'>),
          }))
        );
        setLoading(false);
      },
      (err) => {
        setError(err.message);
        setLoading(false);
      }
    );
  }, []);

  return { reports, loading, error };
}

export async function createReport(input: NewReportInput, user: User) {
  await addDoc(reportsCol, {
    ...input,
    status: 'lost' as DogStatus,
    ownerId: user.uid,
    ownerName: user.displayName ?? 'ไม่ระบุชื่อ',
    createdAt: serverTimestamp(),
    updatedAt: serverTimestamp(),
  });
}

export function setReportStatus(id: string, status: DogStatus) {
  return updateDoc(doc(db, 'reports', id), { status, updatedAt: serverTimestamp() });
}

export function deleteReport(id: string) {
  return deleteDoc(doc(db, 'reports', id));
}
