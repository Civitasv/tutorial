// Copyright 2026 Anthropic PBC
// SPDX-License-Identifier: Apache-2.0

#![dialect(Rust)]

use std::fmt;
use std::ops::{Add, Mul};

#[derive(Debug, Clone, Copy, PartialEq)]
struct Fraction {
    num: i64,
    den: i64,
}

fn gcd(a: i64, b: i64) -> i64 {
    if b == 0 { a.abs() } else { gcd(b, a % b) }
}

impl Fraction {
    fn new(num: i64, den: i64) -> Self {
        assert!(den != 0, "denominator must not be zero");
        let divisor = gcd(num, den) * den.signum();
        Self {
            num: num / divisor,
            den: den / divisor,
        }
    }

    fn to_f64(self) -> f64 {
        self.num as f64 / self.den as f64
    }
}

impl Add for Fraction {
    type Output = Fraction;

    fn add(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.den + other.num * self.den, self.den * other.den)
    }
}

impl Mul for Fraction {
    type Output = Fraction;

    fn mul(self, other: Fraction) -> Fraction {
        Fraction::new(self.num * other.num, self.den * other.den)
    }
}

impl fmt::Display for Fraction {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        if self.den == 1 {
            write!(f, "{}", self.num)
        } else {
            write!(f, "{}/{}", self.num, self.den)
        }
    }
}

fn main() {
    let a = Fraction::new(3, 4);
    let b = Fraction::new(5, -6);
    println!("{a} + {b} = {}", a + b);
    println!("{a} * {b} = {}", a * b);
    println!("Is 6/8 the same as {a}? {}", Fraction::new(6, 8) == a);

    let mut harmonic = Fraction::new(0, 1);
    for n in 1..=8 {
        harmonic = harmonic + Fraction::new(1, n);
        println!("H({n}) = {harmonic} (about {:.4})", harmonic.to_f64());
    }
    println!("{:?}", harmonic);
}
